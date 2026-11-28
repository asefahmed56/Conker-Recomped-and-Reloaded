# macOS arm64 port plan

Target: native `aarch64-macos` on Apple Silicon (developed on an M3 Pro: 6P + 6E cores, 18-core GPU, 150 GB/s).
Estimate: 2–3 focused weeks; first boot to the main menu in about 4–6 days. Nothing here is built or measured yet.

Paths below are in `live-and-recompiled/` unless they start with `src/` of the launcher.

## Status (27 November 2026)

Mabec-games already had a `macos` branch of live-and-recompiled. The fork's `macos-arm64` branch is that branch with
`launcher` merged in, plus the fixes below. On this M3 Pro, `xbe_recomp`, `xbe_symbols`, Setup and the game's host
library (runtime, hooks, ImGui) build natively for arm64 with Apple clang. Recompiling and linking the game itself
needs the disc.

| Item | State | Where it was done |
|---|---|---|
| 1.1 toolchain | Done another way: Apple clang and ld64 (`-force_load`), not Zig | `macos` branch, `cmake/XbeRecomp.cmake` |
| 1.2 Linux-only calls | Done: `shm_open`, `pthread_setname_np`, `crash_posix`, CPU name; `/proc/self/exe` → `_NSGetExecutablePath` | `macos` branch; the `/proc` part in `macos-arm64` |
| 1.3 16 KB pages | Done: on big pages the guest space is mapped read-write up front, Decommit zeroes | `macos` branch, `kernel/memory.cpp` |
| 1.4 SSE | Done: scalar fallback in `interp.cpp`, `memcmp` in `render_thread.cpp`, `core/mem.cpp` is Windows-only | `macos` branch |
| 1.5 point sprites | Done: points drawn as quads from the vertex stage | `macos` branch, `gpu/vertex.cpp`, `gpu/shaders.cpp` |
| 3.1 QoS | Done: game threads and the render thread at `QOS_CLASS_USER_INTERACTIVE` | `macos-arm64` |
| Bug | Fixed: `Ticks()` called itself on x86, so `XBE_PERF` recursed forever on Linux and Windows | `macos-arm64` |

### First test with the disc (27 November 2026)

1. The USA disc built to a native arm64 `Game` in 2 minutes 8 seconds, with no errors.
2. The game ran on MoltenVK 1.4.2 (Vulkan 1.4) at 60 FPS. The menu showed the whole room.
3. The game closed with exit code 0. There was no crash report.
4. The first run built 124 shader pipelines and had stops of up to 7 seconds. The next run used the saved
   shader records: it built 1 pipeline.
5. The log has one warning: four sound functions run the game's original code.
6. A frame capture shows only parts of the room. The capture reads the target before the frame is complete.
   This is a fault of the capture tool, not of the game.

### Play test (27 November 2026)

1. The game ran for 16 minutes and closed with exit code 0. There was no crash report.
2. The test went through 6 levels: the front end, the throne room, the windmill, the training level and the
   training cave.
3. The log has no new warnings and no errors.
4. All stops of more than 200 ms occurred at a level load or at the first build of a shader pipeline. The game
   built 192 new pipelines in the new levels. The saved shader records prevent these stops on the next visit.

### Background pipeline builds (27 November 2026)

The setting `async_pipelines` builds new pipelines on worker threads. It is on by default since the eight-level
test; set `async_pipelines = false` in `settings.toml` to build on the render thread again. On two new levels, the render thread waited 2627 ms with it off and 0 ms with it on. A new object can be
missing for a few frames the first time it appears.

A 6.5-minute play test in a new level (the haunted house) with the setting on: the render thread waited 0 ms for
42 new pipelines, the longest build took 233 ms, and the game closed with exit code 0. The 5 frames over 200 ms were
all loads (the game start, the level, text and speech files, and the return to the front end). The player saw no
late or flickering objects.

To check the picture in a test, capture the game window with `screencapture -x -o -l <window id>`. The window id
comes from `CGWindowListCopyWindowInfo` for the owner `Game`. The app that runs the shell needs the Screen Recording
permission, and macOS applies that permission only after the app restarts. The game's own frame capture
(`XBE_CAPTURE_AFTER`) saves its targets before the frame is complete, so do not use it to check the picture.

### Level loads (27 November 2026)

A level load with warm shaders (the haunted house, checkpoint 170) took 766 ms. A 1 ms stack sample of that load:

| Thread | Share | Work |
|---|---|---|
| Game thread | 43% | The game's recompiled code. One function, `sub_0054AAD0`, took 43% of that time. Its byte reads and bit shifts look like a decompressor, but this is not confirmed. |
| Game thread | 17% | Waits for a frame slot at `Present` (normal frame pacing) |
| Game thread | under 1% | File reads |
| Render thread | 54% | Idle |

The loads are game code on the CPU, not file reads and not the renderer. The house rules forbid changes to the
compile options of the recompiled code.

The hot function is a decoder for Microsoft's LZ77+Huffman format ("Xpress Huffman"), which the [MS-XCA] Open
Specification, section 2.2, describes:

1. The game's function at 0x54AE40 decodes one block. It checks the sizes (at most 64 KB of output), builds the
   Huffman tables from the first 256 bytes with 0x54A920, then calls the decoder at 0x54AAD0.
2. The 256 bytes hold the code lengths of 512 symbols, 4 bits each. Symbols 0 to 255 are literal bytes; symbols
   256 to 511 are matches with a length of at least 3.
3. The decoder reads 16-bit words into a 32-bit bit register, and looks up the top 10 bits in a table. Longer
   codes go to a second table.
4. One caller in the game (at 0x4161C9) uses it.

A native decoder written from the specification could replace 0x54AE40. In the sample, the decoder took about
190 ms of a 766 ms load (about 24%). If native code is 2 to 4 times faster, a load is 90 to 140 ms shorter. These
factors are an estimate, not a measurement. The replacement must give the same output bit for bit; a debug mode can
run both decoders on each block and compare them.

Note: a debug warp to a level by name (`XBE_WARP=<level>:<spawn>`) can stop on the game's missing-data screen. Warp
to a checkpoint number instead.

### Single-core mode (27 November 2026)

Section 2 is done as a troubleshooting setting, off by default: `single_core = true` in `settings.toml`.

1. A guest thread must hold a baton (a fair ticket lock) to run game code. Each handover orders memory, as the
   console's one CPU did.
2. A thread gives up the baton in host waits, in the three host locks that guest threads take, and at a kernel call
   after 2 ms when another thread waits.
3. A watchdog logs a thread that holds the baton for more than 1 s while others wait.
4. On five levels, the mean frame rate was the same with the setting on and off (58 to 60 FPS). There were no
   watchdog warnings, errors or hangs.

Not done: yields at loop back-edges (2.3), because no hang showed without them, and the frame comparison in the
headless harness (2.5), which builds only on Linux. If a player reports a rare hang or crash on a Mac, ask them
to try `single_core = true`. If it fixes the problem, consider it as the default on ARM.

### Eight-level test with default settings (27 November 2026)

The build with all of the above, at its default settings (single core and background builds off), 30 s on each
level after it loads:

| Checkpoint | Level | Mean FPS | Lowest second | Slow frames | Errors |
|---|---|---|---|---|---|
| 7 | TrainingLevel | 59.5 | 50.5 | 2 | 0 |
| 12 | Windmill | 59.6 | 47.7 | 1 | 0 |
| 40 | Windmill | 59.6 | 46.7 | 1 | 0 |
| 60 | BarnInside (new) | 58.0 | 11.6 | 2 | 0 |
| 100 | BrontoCavern | 59.5 | 44.9 | 1 | 0 |
| 120 | PooCabin (new) | 57.6 | 6.7 | 2 | 0 |
| 150 | Canyon | 59.7 | 49.3 | 1 | 0 |
| 170 | HauntedHouse | 59.9 | 57.4 | 1 | 0 |

Each game ran to the end, with a moving picture and a correct capture. The low seconds in the two new levels are
first-time pipeline builds (15 and 31) on the render thread.

After this test, `async_pipelines` became the default. With no `settings.toml`, a new level (DogFishNursery,
checkpoint 80) built 29 pipelines in the background and none on the render thread. Its lowest second was 53.3 FPS.

A warp straight to the multiplayer front end (level 70) loads and draws, but skips the menu steps that set up its
controls, so it does not answer input. On a keyboard, the multiplayer screens from the main menu take Space for A,
E for B and W A S D; a controller works better.

Still open: Setup still named `setup-linux` on macOS (4.1), and sections 3.2–3.3 and 4.

## 1. Build the game for macOS

| # | Work | Where | Effort |
|---|---|---|---|
| 1.1 | `cmake/zig-macos.cmake`: `-target aarch64-macos -mcpu=apple_m3`, macOS SDK as sysroot for SDL's frameworks | `cmake/zig-glibc.cmake` is the model | 0.5–1 day |
| 1.2 | Linux-only calls: `memfd_create` → `shm_open` + `shm_unlink`; `/proc/self/exe` (4 sites) → `_NSGetExecutablePath`; `pthread_setname_np(name)` takes one argument; `crash_posix.cpp` register names | `runtime/kernel/memory.cpp:66`, `runtime/app/main_sdl.cpp:316`, `runtime/kernel/boot.cpp:207`, `setup/main.cpp:132`, `conker/game/stickwatch.cpp:156` | ~1 day |
| 1.3 | Guest space: drop the `0x100000000` mmap hint (the main binary loads there on arm64); round commits and protections to 16 KB host pages | `runtime/kernel/memory.cpp`, `runtime/kernel/memory.h:6` | 0.5–1 day |
| 1.4 | SSE intrinsics (~25 calls): `sse2neon` or scalar fallbacks | `runtime/core/mem.cpp`, `runtime/gpu/interp.cpp`, `runtime/gpu/render_thread.cpp` | ~2 hours |
| 1.5 | MoltenVK has no geometry shaders: expand point sprites into quads in the vertex stage, drop the `geometryShader` requirement | `runtime/gpu/shaders.cpp:1136`, `runtime/gpu/vulkan.cpp:1627` | 1–3 days, plus 2–5 days of visual fixes |

## 2. Threads: one guest thread at a time (single-core mode)

The Xbox had one CPU core. The port runs guest threads in parallel, and the game's plain loads and stores rely on
x86's strict ordering (TSO), which ARM doesn't give. LOCK-prefixed instructions are already `__atomic` SEQ_CST, and
dispatch level is already a lock (`runtime/kernel/xboxkrnl.cpp:218`). Lock-free handoffs written with plain `mov`
remain a risk.

Plan: a build switch (`XBE_SINGLE_CORE`, on by default for arm64) that runs guest code under one global lock, as the
Xbox's single core did. One M3 P-core is far faster than the Xbox's 733 MHz Pentium III, and the game's logic is
mostly serial, so little speed is lost.

| # | Work | Where |
|---|---|---|
| 2.1 | The guest lock: taken when a guest thread starts (`pthread_create` lambda), released when it exits. Build it from a C++20 `std::atomic<uint32_t>` with `wait` / `notify_one`, not `std::mutex`: macOS's default pthread mutex is slow at the frequent handoffs 2.3 causes | `runtime/kernel/threads.cpp:114` |
| 2.2 | Release around every host-side block: `WaitFor`'s `g_cv.wait_for`, sleeps, file and network waits, the D3D and DirectSound waits | `runtime/kernel/objects.cpp:190`, `kernel/files.cpp`, `xdk/xnet.cpp`, `xdk/d3d8.cpp`, `xdk/dsound.cpp` |
| 2.3 | Preemption: a guest spin loop that never calls the kernel would hold the lock forever (the Xbox's timer interrupt let other threads in). Have the recompiler emit a yield at `PAUSE` (now a no-op) and a countdown at loop back-edges that yields every N iterations | `recomp/codegen_int.cpp:82` |
| 2.4 | A watchdog log line when one thread holds the lock for more than ~100 ms, to find missed release points | `runtime/kernel/threads.cpp` |
| 2.5 | Test: the headless harness (`src/harness/`) plays a scripted run to the same frame with the switch on and off, and the frames must match | `harness/pad_script.cpp` |

Risk: a missed release point deadlocks the game. 2.4 and 2.5 exist to catch that.
Effort: ~1 day for 2.1–2.2, ~1 day for 2.3–2.5.

## 3. Apple Silicon tuning (after it runs)

| # | Work | Where | Effort |
|---|---|---|---|
| 3.1 | QoS: `pthread_set_qos_class_self_np(QOS_CLASS_USER_INTERACTIVE, 0)` on the game, render and audio threads, so macOS keeps them on P-cores | next to `runtime/gpu/draw.cpp:92` (the Windows-only priority) | ~1 hour |
| 3.2 | Tile memory: every render pass loads and stores every attachment; use `CLEAR` / `DONT_CARE` where the game never reads a target back | `runtime/gpu/vulkan.cpp:2238` | 1–2 days, optional |
| 3.3 | Unified memory: zero-copy guest memory to the GPU (`VK_EXT_external_memory_host`), if MoltenVK supports it | `runtime/gpu/` | later |

## 4. Launcher and packaging

| # | Work | Where | Effort |
|---|---|---|---|
| 4.1 | `Q_OS_MACOS` branches: setup tool name, Zig archive name, URL, SHA-256 and size for `aarch64-macos` | `src/install.cpp:40-118`, `src/paths.cpp`, `src/keys.cpp`, `src/main.cpp` | ~0.5 day |
| 4.2 | App Translocation: a quarantined `.app` runs from a random read-only path, which breaks "everything next to the launcher"; keep the data folder beside the `.app` or tell the player to clear the quarantine flag | `src/paths.cpp` | ~0.5 day |
| 4.3 | `tools/make-macos.sh`: `.app` bundle with Qt (`macdeployqt`), the kit, Zig and licences, ad-hoc codesigned | `tools/` | ~1 day |
| 4.4 | CI: a `macos-14` arm64 job for the launcher smoke test | `.github/workflows/build.yml` | ~0.5 day |

## Fallback: Rosetta

An `x86_64-macos` build under Rosetta 2 skips 1.4 and section 2 (Rosetta keeps x86 ordering), for about 1 week of work.
Apple has said Rosetta's general availability winds down after macOS 27, so this is a stepping stone, not the target.

## Unchecked

- Whether MoltenVK exposes mesh shaders or `VK_EXT_external_memory_host`.
- Whether upstream `giacomozama/live-and-recompiled` already has macOS work.
- Building a kit needs the game's `default.xbe` from your own disc.

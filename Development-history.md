# Development history

How the port got from "is this possible?" to "playable" in about three weeks (2026-11-19 to 2026-12-05). Each
iteration says what was done and what improved, with the measurement that showed it. Full detail, including what
failed, is in [docs/DEVLOG.md](https://github.com/psyrax/child-of-eden-recomp/blob/main/docs/DEVLOG.md).

Unless stated otherwise, numbers come from the build machine (RX 9070 XT, 1280x720, vsync on) and from the
scripted test harness (`tools/test/run.sh`); "run N" is the harness run number in the log.

## At a glance

| Iteration | Date | Milestone | Key number |
|---|---|---|---|
| 0. Feasibility | 11-19 | Tools chosen, game inventoried | 46,579 functions translated by rexglue codegen |
| 1. First build | 11-19 | Links and boots, then stops aborting | 6 of 17 binaries had an unsorted unwind table |
| 2. First frame | 11-19 | Title, save, intro, first level on a real GPU | 59–60 fps in title, hub and Matrix |
| 3. Playable | 11-19/20 | Controller, audio, package for the handheld | Audio continuous; 1.4 cores, 643 MB RAM |
| 4. On the handheld | 11-20 | First person playthrough on a ROG Ally | Crash fixed; shader cache for stutters |
| 5. Frame rate | 11-20 | 30/15 fps drops removed | 26 min at 60.0 fps (run 431) |
| 6. All archives | 11-21 | Bot finishes all six archives | Matrix → Hope, no crash (runs 422–504) |
| 7. CPU and power | 11-21 | GPU wait no longer spins | 138 % → 53 % of a core; 30.5 → 17.4 W |
| 8. Battery | 11-22/24 | 30 fps on battery at the start of level 2 fixed | 46 → 60.0 fps on the Ally |
| 9. Public release | 11-25 | English repository, patches as a series | Verified end to end from the public scripts |
| 10. Evolution projectiles | 11-25/26 | Hits from outside the view fixed | 60.0 fps with readback on in Evolution |
| 11. Windows | 11-25/26 | Builds and runs on Windows (Vulkan, D3D12) | Evolution at 60 fps, no crash |
| 12. Human playthrough | 12-03 | Matrix and Evolution completed by a person | — |
| 13. Phoenix | 12-03/05 | Evolution final boss on an integrated GPU | 53–54 → ~58 fps on a Radeon 740M |

## 0. Feasibility (2026-11-19)

- The executable was inventoried: a custom engine (not Unreal Engine 3 as first assumed), Lua 5.1.2, D3D9 linked
  statically with HLSL compiled at run time, WMV video, XMA audio, Kinect imports. 218 imports, 10.4 MB of code.
- Two toolchains were measured. XenonRecomp (hedge-dev) found 65,843 functions but needs a hand-written runtime and
  XenosRecomp for shaders. **rexglue-sdk** translated 46,579 functions with 3 diagnostics, ships a full runtime
  (kernel, XAM, audio, input, a Xenos GPU emulator on Vulkan) and implements 179 of the 218 imports. Because the game
  compiles its shaders at run time, a shader recompiler is not needed. rexglue became the path.
- Result: [docs/FEASIBILITY.md](https://github.com/psyrax/child-of-eden-recomp/blob/main/docs/FEASIBILITY.md).

## 1. First build: from abort to running (2026-11-19)

- The translated code compiled and linked on the x86_64 build machine (clang/lld 21, in Docker).
- It aborted after one second: every C++ exception ended in `std::terminate`. Root cause, confirmed three ways (gdb,
  reading lld/libgcc sources, measuring the table): lld 21 places `.ltext` before `.eh_frame_hdr` and sorts the
  lookup table unsigned, libgcc reads it signed. 6 of 17 binaries were affected.
- Fix: `tools/build/sort_eh_frame_hdr.py`, a post-link step that re-sorts the table. After it, the game ran until the
  timeout with no abort.

## 2. First frame and first level (2026-11-19)

- With a real GPU (Vulkan, RADV) and headless gamescope: title screen, new save, prologue, intro video, the archive
  selector and **the first level, Matrix**, with HUD and tutorial.
- The save file is written and read back; with it, boot goes straight to the hub (~35 s).
- Measured: a stable 59–60 frames per second in title, hub and Matrix.

## 3. Playable (2026-11-19/20)

- Controller mode chosen as the focus (Kinect out of scope). The reticle follows the stick, tutorials close, the
  level advances.
- Audio works (continuous signal at 48 kHz; a tester listened and confirmed it sounded clean).
- A package for the handheld (`play.sh`, Steam artwork), an in-game settings menu driven by the controller (hold
  START), FXAA, internal resolution scaling (`--scale=2` = 1440p), a frame limiter and optional 120 Hz.
- First bot: survives 20 minutes in Matrix, but dies and does not finish the level yet.

## 4. On the handheld (2026-11-20)

- First person playthrough on the ROG Ally: almost all of Matrix with a physical controller and rumble. Reported:
  feels right, some stutters, and **a crash**.
- Crash: the runtime's shader disassembler formatted a null name for a vertex format missing from its table. Fixed in
  the runtime (writes `FMT_<n>`).
- Stutters: the launcher was not passing the shader cache folder, so every session recompiled every shader. Fixed;
  the package also ships a pre-built shader cache. (Likely cause of the stutters; not measured on the handheld.)
- XMA audio: a crash and a hang (one run wrote 90 GB of log) on invalid packets. Fixed in the runtime (patch 0003).

## 5. Frame rate: the memexport readback (2026-11-20)

- Symptom: minutes at 48, 30 and 15 fps. Cause, found with gdb stack sampling: the runtime copied GPU-computed data
  (memexport) back to memory and **waited for the GPU on every draw**.
- Fix at that time: readback off by default. Run 431: **26 minutes, all at 60.0 fps**.
- Debug cheats for the bot (invincibility, auto-aim) so it can finish levels: Matrix (run 422) and Evolution (run
  427) completed.

## 6. All six archives (2026-11-21)

- Artifacts after changing level (stale geometry): the runtime's page-state tracking missed writes when a level was
  unloaded; fixed by invalidating GPU-side page state when physical memory is allocated.
- Beauty hung the GPU (`VK_ERROR_DEVICE_LOST`): a vertex stream with no memory behind it. Narrowed down with new
  diagnostics (`EDEN_GPU_DRAWS`, `EDEN_GPU_SKIP`) and fixed. The bot finished Beauty and Passion (run 474, 45 min at
  59.8–60.0 fps).
- Journey stayed black in area 5: a video file read returned 0 bytes when `ReadFile` completed immediately. A hook
  copies the bytes from the `OVERLAPPED`; the bot finished Journey (run 502) and **Hope (run 504)**. All six archives
  completed, with results, achievements and saves.
- Settings menu in seven languages with a selector.

## 7. CPU and power (2026-11-21)

- Profiling showed 62 % of the process's CPU in the game's own D3D wait loop, spinning on the main thread.
- A hook makes the wait sleep 200 µs per iteration after 50 µs of spinning: **~138 % → ~53 % of one core**, CPU
  package **30.5 W → 17.4 W** (idle 13.9 W), still 60.0 fps. A register lookup on every GPU register write became a
  table.
- One stutter of 26–60 ms around second 169 of Matrix was investigated and narrowed down (not pipelines, syscalls or
  runtime locks), but not solved.

## 8. Battery (2026-11-22/24)

- Report: on battery the second level started at 30 fps. Cause: the runtime re-copied ~47 MB per frame, 99.7 % of it
  unchanged (`clear_memory_page_state`). The option is now off in `play.sh`.
- Verified on the ROG Ally on battery: **60.0 fps, 9 frames of 33 ms in the whole run (before: ~950 and 46 fps)**.
  Then checked on all six archives with the bot (runs 531–534, 60.0 fps, no crash, no broken geometry in sampled
  frames).
- Real video with audio of test runs (patched gamescope for PipeWire capture). AMD FSR 1 through gamescope measured.

## 9. Public release (2026-11-25)

- Everything translated to English and published in this repository: build and test scripts, the runtime changes as a
  patch series against the official rexglue-sdk v0.11.0, the hooks, containers and documentation. No game content.
- Verified end to end on the build machine with only the public scripts: official SDK → patches → codegen → build →
  package → a bot run of Matrix at 60 fps. The handheld was updated with this build.

## 10. Evolution projectiles (2026-11-25/26)

- Player report: in Evolution, hits came from projectiles nobody could see. With the readback off, the whale's
  projectiles spawned at the origin of the world, because their positions are computed on the GPU.
- Patch 0006: a readback that never waits (the copy is picked up a few frames later): 60.0 fps with readback on.
- With it on everywhere, Beauty, Passion, Journey and Hope crashed after minutes. Patch 0007 writes back only what the
  GPU changed, and a hook turns the readback on only in Evolution (`EDEN_READBACK_LEVELS`).
- Option to skip the 15 s of boot warnings (`play.sh --skip-warnings`).

## 11. Windows (2026-11-25/26)

- The SDK and the game build and run on the developer's Windows PC (NVIDIA) with Vulkan and D3D12, with a launcher.
  Evolution with the readback on: 60 fps, no crash (Vulkan).
- HDR prototypes (a FP16 "shadow" of the final merge, scRGB output) for D3D12 and Vulkan, off by default.
- Not published yet: the Windows scripts, the Windows-specific changes, the launcher and the HDR patches.

## 12. A person finishes Matrix and Evolution (2026-12-03)

- Both archives completed by a person on the ROG Ally.
- Reported: frame drops on battery when Evolution's final boss (the phoenix) fills the screen. Measured on an
  integrated Radeon 740M as a stand-in: the boss is GPU-bound (fill rate), not caused by the readback hook.

## 13. The phoenix (2026-12-03/05)

- A per-pass GPU timing diagnostic showed the memexport readback copies as the largest single cost on the boss:
  ~52 exports per frame, ~45 repeating a range, each copying its whole range — about 48 MB per frame.
- Patch 0008 batches them, one copy per destination buffer: ~4 MB per frame. On the 740M the boss went from
  **53–54 to ~58 fps** (warm shader cache). On the ROG Ally on AC power: 60.0 fps for 10 minutes. The test on battery is
  pending.
- The hooks were split by topic (`game/src/eden_*.cpp`) and `eden_names.h` gives readable names to every hooked game
  function, with the evidence for each name.
- Ghidra (and the REA agent tooling) were tried for naming more functions: 7 new names, and Ghidra cannot decode the
  console's VMX128 vector instructions (27.5 % of functions cut short). Not adopted beyond one-off queries.

## What made the difference

- **Measuring before changing.** Several first hypotheses were wrong (the 27 s "boot wait", the readback causing the
  phoenix drops); the log keeps them.
- **A bot that can finish the game.** With cheats it is not a playtest, but it turned "does level 5 crash?" into a
  45-minute unattended run, and every change since has been checked against it.
- **A person on real hardware.** The crash on the handheld, the stutters, the battery drop and the invisible
  projectiles were all found by playing, not by the bot.

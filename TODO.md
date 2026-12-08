# TODO

What is still missing for the port to leave "work in progress". Each item says why it matters and what is known.
Last updated: 2026-12-06. The short version is in the [README](https://github.com/psyrax/child-of-eden-recomp#todo).

## Play-testing

- [ ] **A person plays Beauty, Passion, Journey and Hope end to end.** Only the bot has finished them, with
      invincibility, auto-aim and (from Journey on) extra damage. Every real problem so far (crash on the handheld,
      stutters, battery drop, invisible projectiles) was found by a person, not by the bot.
- [ ] **Evolution final boss on the ROG Ally on battery, with patch 0008.** On AC power it held 60.0 fps for 10
      minutes; the drops were reported on battery.
- [ ] **A level-by-level checklist of a human playthrough** (what was played, on which build, what was seen).

## Performance

- [ ] **Remaining GPU cost of the Evolution final boss**, if battery play still drops frames: an FP16 post-process
      pass at 320 px costs about 1.8 ms on the Radeon 740M and has not been touched. Rendering is already at the
      console's native 1280x720, so there is no lower internal resolution to fall back to.
- [ ] **One 26–60 ms stutter around second 169 of Matrix**, once per run. Ruled out: shader pipelines, long system
      calls, runtime locks. It looks like the game waiting for its own loader threads; the routine was not
      identified.
- [ ] **Power on battery** is 28–30 W in the start of the second level; it was not worked on.

## Platforms

- [ ] **Windows:** publish the build scripts, the Windows-specific runtime changes and the launcher; make a package.
      It runs on the developer's PC (Vulkan and D3D12) but has had far less play time than the Linux build.
- [ ] **HDR:** D3D12 and Vulkan prototypes exist (off by default). They need a review on a real HDR monitor, then
      to be published as patches. Note: their numbers in the private series (0008–0015) collide with patch 0008 here
      and will be renumbered.
- [ ] **Xbox Series X|S:** plays on a Series X in Developer Mode
      ([docs/xbox.md](https://github.com/psyrax/child-of-eden-recomp/blob/main/docs/xbox.md)). Left: switch the TV to
      HDR from the app (the console reports no SMPTE 2084 mode at 4K 59.94 Hz) and try a Series S.
- [ ] **Gyro aiming on the ROG Ally:** implemented, but InputPlumber presents the controller without the sensor.
      Only tested with a virtual controller.

## Correctness

- [ ] **Memexport readback outside Evolution.** It is on only in Evolution because in other archives the late copy
      eventually crashed the game. A crash with the same signature (`sub_82DEA568`) was seen once in Evolution with
      the old per-export path (`EDEN_MEMEXPORT_BATCH=0`).
- [ ] **`clear_memory_page_state=false`** (the battery fix) was checked on all six archives only with the bot and
      sampled screenshots, not frame by frame. If broken geometry appears, `--gpu.xenos.clear_memory_page_state=true`
      restores the old behavior.
- [ ] **Shader with an unnamed vertex format**: the crash is fixed, but whether that shader draws correctly is
      unknown.
- [ ] **120 Hz mode** (`--hz=120`): the game logic runs faster at 120 Hz (Matrix ends earlier). Experimental; keep
      60 Hz for normal play.
- [ ] **Stubbed imports:** 39 imports are stubs (Kinect, profile, `LDI*`, `XamCache*`); no visible effect so
      far in controller mode.

## Polish

- [ ] Settings-menu translations reviewed by native speakers (French and Italian not even screenshotted).
- [ ] Nobody has reviewed the recorded test videos by eye and ear; they were only measured.
- [ ] Name more of the hooked game functions (`game/src/eden_names.h` lists the ones without evidence yet).

## Maintenance

- [ ] Rebase the patch series when rexglue-sdk publishes a newer release (the series targets v0.11.0).
- [ ] Linking with lld 20 (what the SDK expects) would make the `.eh_frame_hdr` post-link step unnecessary; not tried.

## Experiments (not required for "done")

- [ ] **VR on a physical Meta Quest 2.** OpenXR output, head tracking and controller poses exist but were only run
      against Monado's simulated headset.
- [ ] **Kinect mode.** Out of scope for the playable package; the VR fork has synthetic hands instead of a sensor.

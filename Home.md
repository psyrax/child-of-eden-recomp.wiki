![Status: playable, work in progress](https://img.shields.io/badge/status-playable%20%C2%B7%20work%20in%20progress-yellow)

# Child of Eden — static recompilation

An unofficial static recompilation of **Child of Eden** (Xbox 360, 2011) into a native x86_64 executable for **Linux**,
**Windows** and **Xbox Series X|S** (Developer Mode, as a sideloaded UWP package). The game's PowerPC code is translated to C++ with
[rexglue-sdk](https://github.com/rexglue/rexglue-sdk) and linked against its Xenia-derived runtime, which renders
with Vulkan. No emulator runs at play time.

**Status: playable, work in progress.** All six archives can be finished; Matrix and Evolution have been completed by
a person on a ROG Ally, the other four only by the test bot with debug cheats. See [[TODO]] for what is left.

The repository holds no game code and no game data. To build anything you need your own copy of the game; the build
output contains game code and data and must not be redistributed. Since v0.3.0,
[releases](https://github.com/psyrax/child-of-eden-recomp/releases) include a Linux package that builds the game on
your machine from your own disc image; no release contains the game itself.

## Pages

- [[Development history|Development-history]] — what was done in each iteration and how the port improved, with the
  measurements behind each step.
- [[TODO]] — what is still missing, and why.

## In the repository

- [README](https://github.com/psyrax/child-of-eden-recomp#readme) — build and play instructions.
- [docs/ARCHITECTURE.md](https://github.com/psyrax/child-of-eden-recomp/blob/main/docs/ARCHITECTURE.md) — how the
  pieces fit, design decisions, known issues.
- [docs/DEVLOG.md](https://github.com/psyrax/child-of-eden-recomp/blob/main/docs/DEVLOG.md) — the complete
  engineering log, including the hypotheses that turned out wrong. This wiki is a summary of it.
- [patches/README.md](https://github.com/psyrax/child-of-eden-recomp/blob/main/patches/README.md) — what each
  runtime patch does.

## Machines used

- **Build machine:** x86_64 Linux PC with a Radeon RX 9070 XT (and an integrated Radeon 740M used as a stand-in for a
  handheld GPU). All builds and bot runs.
- **ROG Ally** running CachyOS: where a person plays.
- **Windows PC** with an NVIDIA GPU: Windows build, Vulkan or D3D12 (scripts not published yet).
- **Xbox Series X** in Developer Mode: the UWP port; plays at 1280x720 (Series S not tested yet). See
  [docs/xbox.md](https://github.com/psyrax/child-of-eden-recomp/blob/main/docs/xbox.md).

This project is developed with an AI coding agent directed by a person; see the AI disclosure in the README.

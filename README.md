<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/banner-dark.png">
  <img alt="Mangrove: your own copy, running natively on Windows" src="docs/banner-light.png" width="880">
</picture>

Mangrove runs a game you own on a Windows PC, from a copy you made yourself. It is one app: the Mangrove launcher,
with the Mangrove runtime built in. The runtime runs the game's own code natively and turns its graphics into
Direct3D 12 as it plays; the launcher sets it up, starts it, and shows what it is doing while you play.

This repository holds no game files, code or assets. You need your own copy.

> [!WARNING]
> **Made and tested on one PC.** Every fix and setting here was made and measured on:
>
> - Radeon RX 9070 XT (16 GB), AMD driver 32.0.32029
> - Ryzen 7 7800X3D, 32 GB RAM, Windows 11, 4K output
>
> It is not tested on NVIDIA cards, other AMD cards (RDNA 3, RDNA 2 and older), Intel cards or other processors.
> It may not work there, or may run worse. Reports from other PCs are welcome in [Issues](../../issues).

## What's different

- **One app, not a folder of scripts.** Pick a play setup and press Play. Mangrove checks the PC, copies your saves
  aside, and shows the shaders being built.
- **Every change measured.** Each fix in [CHANGES.md](CHANGES.md) says where it came from, whether it is on, and what
  it measured on the tested PC. The launcher shows those numbers beside each fix.
- **Made on AMD's newest cards.** Fixes for RX 9000 cards and driver 32.0.32029: its shader-compiler crash fixed,
  programs run in the card's own 64-lane waves, and a guard so a compiler crash costs one shader, not the game.
- **Built for long sessions.** The picture fault that broke every session after about 12 minutes is fixed, a shader
  still being built can hold a frame 8 ms at most, and saves are copied before every session. A 1 h 45 min session
  ran with no crash or freeze.
- **It shows its work.** Live shows each frame's time, where the runtime waited and what the card holds; a freeze
  report says in plain words what every thread was doing.

<!-- Screenshot: the Live screen during a real game, with the runtime view. Taken from the release build before
     release; no game picture or name in it. -->

## What it does

- **Play setups.** Pick one and press Play. Each setup is a set of settings measured on the tested PC.
- **Live.** Frame rate, slow frames, card and memory use while you play, read from the runtime itself.
- **The runtime view.** What the runtime is doing right now: the game's threads, the work it hands to the
  graphics card, and where frames wait.
- **Sessions.** Every session you play is recorded with its numbers, whatever the log setting.
- **Saves.** Your saves are copied aside before each session; any copy can be put back.
- **This PC.** Checks the card, driver, memory and free space, and says plainly what needs you.

## Before you start

- Your own copy of the game, of the build Mangrove supports (This PC tells you if yours is another). This README
  does not explain how to make it.
- Windows 11 (64-bit) and a graphics card with DirectX ray tracing 1.1 and shader model 6.6. On the tested card the
  game used up to 13 GB of its memory.
- 32 GB of RAM (the runtime used up to 12 GB) and about 30 GB free for shaders and saves.

## Get started

1. Download the zip from [the latest release](../../releases/latest) and unzip it anywhere.
2. Open `Mangrove.exe` and choose the folder of your copy.
3. Press Play. The first start makes the game's shaders, which takes a while; later starts are quick.

## Play setups

Measured on the tested PC. Game frames only; frame generation doubles what the screen shows.

| Setup | What it is | Measured |
|---|---|---|
| **Steady 30** (recommended) | 30 fps cap | 30 fps 87% of the time over 90 min of play, no crash or visual glitch (an earlier build; see below) |
| Steady 30, frame generation | 30 fps cap, FSR at 0.667, frame generation 2x | 29.6 game fps (about 59 on screen) over 15 min (2026-12-10) |
| Uncapped | 60 fps cap, no upscaler or frame generation | 46.0 fps average over 55 min (see below); 1% low 18.9 fps; 1.2% of frames slower than 30 fps; longest 1.9 s |

The Uncapped numbers are this release's first run, 2026-12-12: unzipped into a new folder, Mangrove.exe, Uncapped,
Play, the story's opening played from the start. They cover the whole session, the menus, the shader preparation and
the loading included; the playing alone averaged 45.2 fps over 51 minutes. Card and RAM use stayed level the whole
hour; the frame rate eased from 49 to 41 as the scenes grew from about 3,500 to 6,300 draws a frame. The tested PC's
graphics driver had already compiled these shaders once, so a new PC's first loading screen will take longer.

The Steady 30 numbers come from an earlier build, a few days before this release: 90 minutes of play held 30 fps in
87% of the 5-second stretches, dipping to 20-25 fps where the game was reading the most from disk, with no crash,
freeze or visual glitch; a later 1 h 45 min session at the cap also ran with no crash or freeze. This release has not
been measured at the 30 cap yet. It is faster: uncapped, its slowest 10% of moments ran at 35 fps, where an uncapped
hour on a build from those days ran at 25.6, so it should hold 30 better in the heavy scenes.

## Known limits

- Rendering above 2560 × 1440 broke the picture (blocky tiles and a seam), so the play setups make the scene at
  2560 × 1440 and scale it to the screen. The fix (big dispatches in four parts, see [CHANGES](CHANGES.md)) is in
  this release but a full 4K render has not been played yet: to try it, make a setup with an upscaler at scale 1.
- The launcher sets the output to fit your main screen; only 3840 × 2160 output was tested. Every output size is
  16:9, so on an ultrawide or 16:10 screen the game plays in a window unless Fill the screen is turned on (it
  stretches).
- Short pauses still happen; the longest in the measured first run was 1.9 s.
- The first start is slow while shaders are made: the menu and the first loading screen wait until they are.

## Build from source

Needs Rust (the version in `runtime/rust-toolchain.toml`), Visual Studio 2022 Build Tools (C++) and the Windows
SDK (for `dxc`).

```powershell
cd runtime
cargo build --release
cd ..\launcher
cargo build --release
```

## What Mangrove changes

The launcher is new. The runtime adds the live counters, the save copies and fixes measured on the tested PC;
each is listed with its numbers in [CHANGES.md](CHANGES.md).

## Reporting a problem

- Open an [issue](../../issues/new/choose) with your card, driver, play setup and what happened.
- Attach the session's log: Sessions → the session → Open log.
- Keep reports about Mangrove: no game names, pictures or game files in issues. Reports that have them are edited
  or closed.

## Credits

Credits for the work Mangrove builds on are in the launcher: click the mark at the top left.

## License

GPL-3.0-or-later; see [LICENSE](LICENSE). Copyright notices are in [NOTICE](NOTICE).

Mangrove is not affiliated with or endorsed by Microsoft, AMD, NVIDIA, or any game's developer or publisher.

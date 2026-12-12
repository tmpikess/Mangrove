# What Mangrove changes

Mangrove is two programs: the **launcher** and the **Mangrove runtime**. This file lists the runtime's changes and
fixes: what each one does, whether it is on, and what it measured.

**How the numbers were measured.** All on the one tested PC in the README's warning (Radeon RX 9070 XT, Ryzen 7
7800X3D, 32 GB RAM, Windows 11):

- One change per run, at the same standing spot in the game, 5 to 10 minutes, with the frame rate capped at 60.
- Runs are compared where the game draws the same amount (the same number of draws a frame), because the frame
  time follows what is on screen.
- A frame time is the time between finished frames, in milliseconds (ms); lower is better. 20 ms is 50 fps.
- Most changes have one run each. Read a difference under about 0.3 ms as small.

**Where a change is on.**

| Word | Means |
|---|---|
| Always | Part of the program; nothing to switch. |
| Default | On unless you turn it off. |
| Setups | Off in the runtime; every play setup in the launcher turns it on. |
| Settings | Set in the settings file the release ships with. |
| Off | Tested and kept off; turn it on only to test it. |

Most changes have a switch. The launcher sets them; its Settings screen lists them.

## This release: 1212d (2026-12-12)

- **Follows your screen.** The launcher reads your main screen (where the game's window opens) and, by default
  ("Match my screen"), sets the output to the largest of the game's sizes that fits it: 3840 × 2160 on a 4K
  screen, 2560 × 1440 on a 1440p or 3440 × 1440 screen, 1920 × 1080 on a 1080p screen. Before, every PC got
  3840 × 2160 output, so a smaller screen did 4K's work and scaled it down. Settings > Screen shows the screen,
  the output and the size drawn, and any of the five sizes can still be picked.
- **Fill the screen.** The game's window starts borderless over the main screen, as Alt+Enter makes it (Alt+Enter
  still switches back). On by default for 16:9 screens; off for other shapes, where the 16:9 picture would stretch.
- This PC shows the main screen. Only 3840 × 2160 output was tested; other sizes are the game's own and untested.
- **True 4K render: fix in, not tested.** A full 3840 × 2160 render (an upscaler at scale 1) broke the picture
  in 12-10 tests. Big dispatches in four parts (below) is the fix for it, already in 1212c; the launcher no
  longer calls that setup broken, but it has not been played at 4K yet.
- Not yet played on the tested PC as a whole session; the runtime changed only in the window code.

## 1212c (2026-12-12)

The first release. What sets it apart from the builds before it:

- **A first session plays like a later one.** The shipped pipeline list (Pipeline pre-warm, below) keeps the
  pipelines the game draws with from the first start, so scenes no longer pause while each is made again. Without
  it, a first session's frame rate sank as it went on.
- **Nothing is recorded unless you ask.** The launcher's recording is off until you turn it on, and the slow-frame
  probe is left out of release builds. Mangrove sends no data about you or your sessions anywhere; the one
  download it makes is the upscaler libraries, and only after you say yes.
- **Measured** as a new player would start it: the README's Uncapped numbers are this release's first run.

## The launcher

New in Mangrove. Play setups, Live, the runtime view, Sessions, save copies and This PC are described in the
[README](README.md). The launcher reads the game's name, version and program from the copy's own
configuration file; it names no game itself.

## Picture and stability

| Change | On | Measured |
|---|---|---|
| **Placed-view shapes.** The root cause of the picture breaking 12 to 16 minutes into every session (sky and water flashing, things missing, dark shadows, holes). Leftover bytes in the game's view descriptions made identical views look new, until the table that numbers them filled. | Always | Before: breakage in every session longer than about 12 minutes. After: a 90-minute session without one glitch. |
| **View cap.** Lets go of views that no longer belong to anything once the cap is reached: a fix for the memory and frame-rate slide after about 30 minutes. Now a safety net behind the fix above. | Default | Not measured alone. |
| **Driver 32.0.32029 compiler fix.** AMD's shader compiler in this driver crashed while building the game's shaders. | Always | 19,073 shaders built, 0 crashes. |
| **64-lane waves on AMD**. Programs run in the card's own 64-lane waves, except four that crash AMD's compiler that way. | Default, AMD cards only | Two passes that took 43 to 68 ms a frame went back to normal. |
| **View heap of 1,000,000.** | Always | Ended a long stall as the world loads. |
| **Core placement.** The game's 7 cores, two threads each, placed on the fastest cores. | Settings | Ended a freeze at one place in the game. |
| **30-minute crash** and **vertex ranges past 4 GiB**. | Always | A 30-minute stability run passed. |
| **Fences kept alive in held waits** and **ray-tracing index sizes**. | Always | Not measured alone. |
| **Tile-mapping race fix.** The graphics queue waits for streamed geometry copies before remapping the same memory. | Default | A fix for page-fault crashes on an RX 9070 XT. |
| **Compiler crash guard.** A crash inside AMD's shader compiler costs one pipeline, named in the log, not the game. | Default | Not measured alone. |
| **No shader freezes.** A draw whose shader is not built yet waits at most 8 ms a frame, then is skipped until it is ready. Something may appear a moment late. | Default | Made for the 11.8 s and 24 s freezes seen on 2026-12-08. |
| **Pipeline pre-warm**. At the start, makes the pipelines earlier sessions drew with (up to 20,000) and keeps them, so a new scene does not pause while they are made. The release ships the list the tested PC's sessions wrote (5,013 pipelines, by number only: no shader code), so it helps from the first session; each session adds its own. | Default | Pipeline waits in play: 14, against 3,395 in the first minute of play without it. About 3 s more at the menu (4,379 pipelines); card memory not higher. A first session with the shipped list: 88 waits in 55 minutes, about 1 s in all. |
| **Card-memory placement race**. | Always | Not measured alone. |
| **Card-memory priorities.** Tells Windows which surfaces to keep on the card when memory runs short: render targets and frame generation first. | Default | Not measured alone. |
| **One skin program left out**. Skips the program at which RX 9000 cards lost the device at one place in the game. | Off | With it on, one skin surface is not drawn. The crash has not been seen since 2026-12-08. |
| **Big dispatches in four parts**. A dispatch with more thread groups than the card takes at once is split in four parts, not two, so a 3840x2160 render (about 259,200 groups) fits. Two parts covered 2560x1440. | Always | Not played at 4K yet. |
| **Compute lists name only compute states.** When a list on the compute queue moves one of the runtime's own textures between states, the graphics-only parts of the state are left out, as the compute queue requires. | Always | Not measured alone. |

## Speed

| Change | On | Measured |
|---|---|---|
| **Build settings.** Whole-program optimization and one code unit. Release builds are made for processors with AVX2 (most from 2013 on). | Always | Built for the test PC's own processor (AVX-512): 23.95 to 21.89 ms a frame at 1280x720, at the same draws. The AVX2 release build: 22.28 ms at slightly more draws (6,882 against 6,542), close to the AVX-512 build. |
| **Half-precision shortcut**. A shorter way to the same half-precision results. | Setups | The same bits for all 4.3 billion inputs, checked offline. 41.6 to 46.0 fps; about 2.3 ms less card time. |
| **Plain multiply**. Drops the rule that 0 times anything is 0 in shader multiplies. Still a test switch: watch for black or bright specks in sky, lights and water. | Setups | 2.6 ms less card time, 8.5% more fps; the picture looked the same indoors. |
| **Plain max and min**. | Setups | 21.50 to 21.30 ms (about 1%). |
| **Placed card buffers**. The card buffers for the game's memory are cut from larger blocks made ahead and wiped on a thread of their own, so the game's threads stop waiting on Windows for new card memory. | Default | 17,467 of 17,474 buffers taken this way in a session. While running: 43.7 fps average against 38.6, and 75% of the time at 40 fps or more against 40% (different scenes, a short session). Card memory not higher. |
| **Plain loads**. Buffer reads through the heap skip a 2 GiB clamp. | Setups | 23.59 to 23.40 ms (about 1%). |
| **Joined submissions**. | Setups | 0.2 to 0.5 ms a frame. |
| **Async compute.** The game's compute work on the card's own compute queue, beside the graphics. | Settings | Calm stretches about 39 fps against 35 (11%). |
| **Render thread priority**. The game's recording threads and the runtime's frame threads at the game's top priority; shader builders are raised while a draw waits on them. | Default | 20.2 to 20.9 ms down to 19.5 ms (about 7%), measured at a low resolution where the card is not the limit. |
| **Reader fixes.** Four fixes to how the game's archives are read. | Always | Pauses over 250 ms: 15 in 33 minutes before, 5 in 47 minutes after, none over 1 s. |
| **Archive reads side by side** on drives that don't seek. | Always | About 4 times faster by its authors' figure. Not measured here alone. |
| **Table sweeps**, the part that stands alone. | Always | Not measured alone. |
| **Texture packer**. Moves textures out of half-empty blocks of card memory. | Setups | Not measured alone. |
| **32 MB texture blocks**, in place of 64 MB. | Always | Card memory 11.3 GB against 12.0 GB, standing, one run each. |
| **Three swap buffers**, not two. | Default | With frame generation: a generated frame for 88% of frames against 80%, and half as many slow presents. |
| **Stream budget** of 4,500 MB card memory for streamed textures. | Default | Below 4,000 MB, textures pop in. |
| **Skip frame generation when behind.** Shows the game's frame alone when the card is behind, not a late generated one. | Default | Not measured alone. |
| **Geometry kept whole**. Streamed geometry is kept whole in card memory, without tile mapping. Uses more card memory. | Setups | No gain standing (47.8 against 48.7 fps); not yet tested while moving through the world. |
| **Fence wait**. The game's fence wait sleeps instead of spinning. | Setups | No change: in play this wait runs under 5 times a second. |

## Tried and kept off

| Change | Why it is off |
|---|---|
| **Ready-made card buffers**. Card buffers made ahead of time on a thread of their own. | A 64-minute session ended clean, but only 4% of buffers came from it. Replaced by placed card buffers. |
| **Grouped constant reads**. | No gain. |

## For the launcher and for finding faults

| Change | On |
|---|---|
| **Live counters**. A block of counters the launcher reads for Live, the runtime view and Sessions. It can be turned off. | Default |
| **Freeze report.** A report when no frame comes for 8 s, with thread stacks at 24 s. | Default |
| **Frame-generation timing.** A pacing line in the log every 5 s while frame generation runs. | Default |
| **Card timing** and **marks after named programs**. The card's busy time per frame. Puts all the card's work on one queue and slows the game, so it switches itself off after one start. | Off |
| **Crash records** and the **performance overlay**. | Off |

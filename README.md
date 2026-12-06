# SMS 3D

**Sega Master System [3-D Glasses](https://segaretro.org/3-D_Glasses) stereoscopic play for RetroArch.**

A fork of [libretro/Genesis-Plus-GX](https://github.com/libretro/Genesis-Plus-GX).
Master System 3-D games alternate left/right eye frames for shutter glasses.
This core splits them up and shows both eyes at once.

## Install

Get `sms3D_libretro.dll` from [Releases](../../releases) and copy it to `RetroArch-Win64\cores`.
Copy `sms3D_libretro.info` to `RetroArch-Win64\info` (core name and license in the core list).

## Core options

| Option | Values |
|---|---|
| Master System 3-D Glasses Output | Side-by-Side / Anaglyph (Dubois red-cyan) / OFF |
| 3-D Frame Rate per Eye | 60fps / 30fps |
| 3-D Convergence (px, + = deeper) | -32 … +32 |
| 3-D Swap Eyes | OFF / ON |

Line of Fire boots straight into its 3-D mode.
Missile Defense 3-D keeps the Light Phaser on port 1 with "Joypad Auto", and the gun aims correctly on a side-by-side screen.

## Build

```
make -f Makefile.libretro platform=win
```

## Notes from the code author

All code in this fork was written by Claude Opus 5.5.

60fps per eye is done by saving state, rewinding, and rendering the other eye again,
so it costs about twice the CPU of the stock core.
Per-game details (where each game keeps its eye flag, which games must not be rewound)
live in one table in `libretro/libretro.c`, in the `SMS3D` section. If a game looks wrong, start there.

## License

Same as Genesis Plus GX: non-commercial, see [LICENSE.txt](LICENSE.txt).
Redistributions may not be sold or used commercially, and modified versions must come with their full source.

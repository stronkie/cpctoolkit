# Stronkie Soft CPC 6128 toolkit

Everything a new chat needs to make, build and test an Amstrad CPC 6128 game (or a CPC port of an Amiga / C64 game)
for Mark Stronks / Stronkie Soft. Nothing has to be downloaded or worked out again.

## Start

Clone `stronkie/cpctoolkit` to `/home/claude/cpctoolkit`. (Until 30 December 2026 this toolkit was the folder `CPC6128/` in the C64 toolkit; this repo is now its only home.)

```sh
. /home/claude/cpctoolkit/setup.sh     # SDCC, ZX0 packer, Caprice32 with the test harness (a few minutes the first time)
cp -r $CPCTK/templates/game <game repo>/6128/src ; cd <game repo>/6128/src ; ./build.sh
```
`build.sh` makes the full game disc and the free demo disc, with the Stronkie Soft intro and a loading picture in front.
On the CPC: `RUN"DISC`.

## What is in here

| | |
|---|---|
| `intro/` | the Stronkie Soft intro (logo drops in, rainbow bars, jingle; SPACE / FIRE skips). `ssintro.bin` is ready to use, `build.sh` makes it again |
| `lib/` | `crt0.s` (start-up, colour bands, sprites, keyboard, AY music and effects, banks, disc), `util.c` (text, menus, save / load, dev mode), `cpc.h` |
| `tools/` | `cc.sh` compile, `mkgame.py` finished disc, `cpcgfx.py` pictures, `cpcmusic.py` music, `cpctest.py` / `cpcrun.py` test in the emulator |
| `templates/game/` | a small complete game to start from (title, menu, sprite, music, save, demo build) |
| `art/` | the Stronkie Soft logo |
| `docs/` | `CONVENTIONS.md`, `LIBRARY.md`, `BUILD.md`, `TESTING.md`, `PORT_LIST.md` |

Created By Mark Stronks, Stronkie Soft

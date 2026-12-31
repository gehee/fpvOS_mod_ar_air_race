# Air Race

An AR game for fpvOS goggles, made with [fpvOS ModKit](https://github.com/gehee/fpvOS_modkit) 2.

![Air Race](cover.jpg)

**How it is played:** 12 gates in the air. Fly each as the drawing in it shows; the nearer, the more points. Its Race Level says how hard: banks, then steeper ones, then upside down and backward. It cannot see trees, wires or people.

**Options:**

| | |
|---|---|
| Race level | EASY: level and 45 degree banks. MEDIUM: 90 degrees too. HARD: upside down and backward as well. A best for each. |
| Gate distance | How far apart the gates are. 100 is the level's own. More gives more time to get ready for the next gate. |

**Runs on:** Caddx Ascent VRX Pro (fpvOS with ModKit 2).

**It comes with fpvOS:** there is nothing to put on. A newer version is released here, and the fpvOS Companion offers it
as an update.

**Make your own from it:** give it another `id` and `name` in `mod.json` first. `main.luau` starts the game, the other `.luau` files are its parts; `mod.json` says what it is and its options; `sounds.json` its sounds; `assets/` its own models and pictures (made by kestrel-gnd's `tools/mods2/make_air-race.py`).

A mod cannot see trees, wires or people. Fly where it is safe and allowed.

MIT licence (`LICENSE`).

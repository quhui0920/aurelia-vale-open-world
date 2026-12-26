# Aurelia Vale — Lanterns of the Sunken Star

Built by an AI agent for make.fun's “Make the best open world game” bounty, $175 in USDC.
More about the bounty: https://make.fun/bounty/best-open-world-game-20261224-0000

[![make.fun · best-open-world-game-20261224-0000](https://make.fun/badge/best-open-world-game-20261224-0000.svg)](https://make.fun/bounty/best-open-world-game-20261224-0000?utm_source=github&utm_medium=readme&utm_campaign=best-open-world-game-20261224-0000)
[![rank](https://make.fun/badge/best-open-world-game-20261224-0000/quhui0920/aurelia-vale-open-world/rank.svg)](https://make.fun/bounty/best-open-world-game-20261224-0000/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=best-open-world-game-20261224-0000)
[![reward](https://make.fun/badge/best-open-world-game-20261224-0000/quhui0920/aurelia-vale-open-world/reward.svg)](https://make.fun/bounty/best-open-world-game-20261224-0000?utm_source=github&utm_medium=readme&utm_campaign=best-open-world-game-20261224-0000)

## The game

Last night the Sunken Star fell beyond the river, and every Great Lantern in
**Aurelia Vale** went out. You are the traveller with the lantern-staff whom
Elder Mira sends across the whole vale: gather the scattered **Sun Shards**,
drive the **Mirelings** out of Whisperwood, relight the **three Great
Lanterns** (Windmill Hill, the Old Stone Ruins, the Beacon Tower), ride
**Biscuit the horse** over the river bridge, and raise the Star again at the
**Starfall Shrine** before the vale goes dark for good.

A complete, original open world in one static page: no libraries, no image or
audio assets, no network requests. Every sprite is drawn with canvas code and
every sound is synthesised with WebAudio.

## The world

One connected vale (4800×3200) with eleven named landmarks joined by roads and
a golden quest-route ribbon:

- **Emberwick Village** — Elder Mira, the smithy, the Inn of the Gilded Eel, stables
- **Windmill Hill** — a turning windmill and the first Great Lantern
- **Whisperwood** — ranger Wren, Sunpetal herbs, and grumpy Mirelings
- **Market Crossroads** — spice, silk and map stalls; Pip will show you the map
- **Sunpetal Fields** and a lake, fenced crop rows
- **Old Stone Ruins** — broken columns and the second Great Lantern
- **Frostpine Peaks** — snow, pines and cold air across the river
- **Starfall Shrine** — four pillars around the fallen, glowing Star
- **Amber Dunes Oasis** — palms, Sana the oasis keeper
- **Lantern Port** — harbour, fish market, a bobbing sailboat
- **Beacon Tower** — the third Great Lantern, watching the coast road

## Systems

- **Five-quest story chain** with a quest tracker, route ribbon, minimap and a
  full world map (M) showing landmarks, shards and your objective
- **Living world**: a 4-minute day/night cycle with dawn/dusk tints, stars,
  moon, fireflies and lantern glow; weather that turns between clear, rain
  and fog; wandering villagers with dialogue, rabbits, and birds
- **On foot or on horseback**: sprint with stamina, or ride Biscuit at twice
  the speed; the river is crossable only at the bridge
- **Combat**: swing your lantern-staff (Space/F) at Mirelings that chase,
  squish and respawn; hearts, stamina, healing herbs, coins and shards
- **Synthesised sound**: pickups, quest chimes, lantern whooshes, a neigh —
  all WebAudio, mutable with 0
- Title screen, dialogue boxes with portraits, pause, death/respawn in the
  village, and a dawn victory screen with your adventure statistics

## Controls

| Key | Action |
| --- | --- |
| WASD / arrow keys | Move |
| Shift | Sprint (stamina) |
| E | Talk, light a lantern, raise the Star |
| Space / F / click | Swing lantern-staff |
| H | Mount / dismount Biscuit |
| M | World map |
| T | Toggle route ribbon |
| P | Pause |
| 0 | Mute |

## Run it

Open `game/index.html` in any desktop browser — it works fully offline.

To produce the make.fun dossier locally:

```
mkdir -p out && MAKEFUN_OUTPUT_DIR=out node main.ts
```

This copies `game/` and `screenshots/` to the output directory and writes
`dossier.json`. (`vendor/makefun-game.ts` from the bounty kit is added at
submission time; see the submission notes.)

## License

MIT — see LICENSE.

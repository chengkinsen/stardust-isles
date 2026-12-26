# ✦ Stardust Isles

A tiny, candy-colored **open-world adventure** in a single HTML file.
The lighthouse went dark and 30 stardust crystals scattered across the
isles. Explore meadows, forests, a sakura grove and snowy peaks, help
three islanders with their quests, then relight the beacon under a
firework sky.

![Daytime on the isles — lighthouse, village and the road east](screenshots/01-cover-day.jpg)
![Night — the repaired beacon sweeps the isles](screenshots/02-night-lighthouse.jpg)
![Talking to Mira about her quest](screenshots/03-npc-quest.jpg)
![Fireworks over the relit lighthouse](screenshots/04-fireworks-win.jpg)

## How to play

Open `game/index.html` in any desktop or mobile browser — that's it.
No build step, no dependencies, no network: the map, art and sound
effects are all generated in code, so it works fully offline.

**Goal:** collect **15 of the 30 stardust crystals**, return to the
lighthouse at the heart of the isles, and press **E** to repair it.
After the fireworks you can keep exploring for all 30 crystals and
every quest star.

## Controls

| Input | Action |
|---|---|
| `W A S D` / arrow keys | Move |
| `Shift` | Sprint |
| `E` | Talk to islanders / repair the lighthouse |
| `N` | Toggle day / night |
| `M` | Sound on / off |
| Touch drag | Virtual joystick (push far to sprint) |
| Touch `E` button | Interact |

## What's in the world

- **2400 × 2400 procedurally generated map** — grassland, forest,
  sakura grove, snowfields, sandy shores, lakes and open sea, with
  dirt roads linking every landmark. Water and buildings block your
  path; the camera follows you across the isles.
- **Landmarks:** a striped lighthouse with a rotating night beam, a
  working windmill, a colorful village, a rainbow-misted waterfall,
  and the sakura grove.
- **30 glowing stardust crystals** to collect, with particle bursts
  and a HUD counter.
- **3 islanders, 3 quests** — Mira the Fisher, Old Finn at the
  windmill, and Sana the Gardener each need your help; finishing a
  quest earns a quest star. A dotted route on the minimap always
  points to your current objective.
- **90-second day–night cycle** — dawn and dusk tints, stars, a full
  moon, blinking fireflies, glowing windows and crystals at night.
- **Circular minimap** marking you, the lighthouse, quest givers,
  landmarks and remaining crystals.
- **Procedural WebAudio sound** — pickup chimes, dialogue blips,
  quest fanfares and firework booms, all synthesized live. `M` mutes.

## Tech notes

Everything lives in `game/index.html` (vanilla JS + Canvas 2D,
`requestAnimationFrame`, capped particle pool, responsive scaling).
Terrain is pre-rendered once to an offscreen canvas; a seeded RNG and
value-noise heightmap make the same isles on every load, and a
flood-fill guarantees every crystal spawns somewhere reachable on foot.

Demo scenes for screenshots: append `?shot=day`, `?shot=night`,
`?shot=dialogue` or `?shot=win` to the URL.

## License

MIT — see [LICENSE](LICENSE).
[![make.fun](https://make.fun/badge/best-open-world-game-20261224-0000.svg)](https://make.fun/bounty/best-open-world-game-20261224-0000?utm_source=github&utm_medium=readme&utm_campaign=best-open-world-game-20261224-0000) [![rank](https://make.fun/badge/best-open-world-game-20261224-0000/chengkinsen/stardust-isles/rank.svg)](https://make.fun/bounty/best-open-world-game-20261224-0000/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=best-open-world-game-20261224-0000) [![reward](https://make.fun/badge/best-open-world-game-20261224-0000/chengkinsen/stardust-isles/reward.svg)](https://make.fun/bounty/best-open-world-game-20261224-0000?utm_source=github&utm_medium=readme&utm_campaign=best-open-world-game-20261224-0000)

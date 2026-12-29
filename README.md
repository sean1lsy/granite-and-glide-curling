# Granite & Glide — Curling

[![make.fun](https://make.fun/badge/best-curling-game-20261228-2125.svg)](https://make.fun/bounty/best-curling-game-20261228-2125)
[![rank](https://make.fun/badge/best-curling-game-20261228-2125/sean1lsy/granite-and-glide-curling/rank.svg)](https://make.fun/bounty/best-curling-game-20261228-2125)
[![reward](https://make.fun/badge/best-curling-game-20261228-2125/sean1lsy/granite-and-glide-curling/reward.svg)](https://make.fun/bounty/best-curling-game-20261228-2125)

An original top-down curling game for the [make.fun best curling game bounty](https://make.fun/bounty/best-curling-game-20261228-2125). Played with keyboard and mouse, fully offline, no network requests.

## How to play
- Move the mouse to aim; arrow keys fine-tune the angle.
- Hold mouse / Space to charge power, release to deliver.
- While the stone slides, sweep by moving the mouse fast back-and-forth (or mash S): friction drops, curl straightens, and a golden brush trail shows where you swept.
- Stones curl sideways as they slow, collide with momentum transfer, and can knock rivals out.
- 4 ends, 6 stones per team per end, closest-to-button scoring, hammer to the team that did not score. Vs AI rival or 2 players, scoreboard, restart, sound toggle.

## Run
Open `game/index.html` in a desktop browser, or serve the folder statically. Entry point: `main.ts` (Node 22) copies `game/` and `screenshots/` to the output directory and writes `dossier.json` via `vendor/makefun-game.ts`.

MIT licensed. Original name, art and sounds.

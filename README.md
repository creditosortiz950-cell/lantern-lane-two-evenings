# Lantern Lane — Two Evenings: Spot 21 Differences Across 3 Lantern-Lit Scenes (Old Street, Fishing Port, Night Market) with Hints, Timer & Star Ratings

[![make.fun · best-spot-the-difference-game-20261215-0400](https://make.fun/badge/best-spot-the-difference-game-20261215-0400.svg)](https://make.fun/bounty/best-spot-the-difference-game-20261215-0400?utm_source=github&utm_medium=readme&utm_campaign=best-spot-the-difference-game-20261215-0400)
[![rank](https://make.fun/badge/best-spot-the-difference-game-20261215-0400/creditosortiz950-cell/lantern-lane-two-evenings/rank.svg)](https://make.fun/bounty/best-spot-the-difference-game-20261215-0400/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=best-spot-the-difference-game-20261215-0400)
[![reward](https://make.fun/badge/best-spot-the-difference-game-20261215-0400/creditosortiz950-cell/lantern-lane-two-evenings/reward.svg)](https://make.fun/bounty/best-spot-the-difference-game-20261215-0400?utm_source=github&utm_medium=readme&utm_campaign=best-spot-the-difference-game-20261215-0400)

A hand-drawn spot-the-difference game set over two evenings in a
lantern-lit harbour town. **3 scenes — Old Street, Fishing Port and
Night Market — with 7 differences hidden in each, 21 in all.** The
same scene is drawn twice, side by side, first evening against
second; click where the two pictures disagree. One static page,
canvas-drawn, no network, no build step.

![Old Street: 3 of 7 differences found, 4 remaining](screenshots/1-play.jpg)
![Fishing Port: a gold hint ring around the lighthouse, 5 remaining](screenshots/2-hint.jpg)
![Night Market: 4 of 7 found among the stalls, 3 remaining](screenshots/3-market.jpg)
![All 21 differences found: 8 of 9 stars](screenshots/4-end.jpg)

## How to play

Open `game/index.html` in a desktop browser (or run `node serve.ts`
and visit http://localhost:8080).

- **Click a difference in either picture** — a green ring and tick
  mark it on both. The HUD always shows **found / 7** and how many
  **remain**, with a row of progress dots.
- **3 hints per scene** (button-free: press **H**): a pulsing gold
  ring circles one unfound difference on both pictures.
- A **timer** runs per scene; a **wrong click adds +5 seconds** and
  flashes a red cross. Found differences ripple and chime
  (WebAudio, synthesized — nothing loads from the network).
- Finish a scene for a **star rating** (up to 3 stars, docked for
  slow times, 3+ wrong clicks, or spending every hint); clear all
  three scenes for a final tally out of **9 stars**.
- Differences to hunt for include a lantern that changed colour, a
  shop sign that reads differently, a cat that moved, a window light
  that went out, a sail that lost its stripes, a lighthouse gone
  dark, a star-shaped lantern, and fruit that changed overnight.
- Keys: **arrows / WASD** move the crosshair · **Enter / Space**
  mark · **Tab** switch picture · **H** hint · **1–3** scene ·
  **R** restart scene · **M** sound on/off.

Staged scenes for screenshots: `?shot=play|hint|market|end`.

## Layout

- `game/index.html` — the whole game (3 canvas-drawn scenes,
  21 differences, hints, timer, star ratings).
- `main.ts` — Node 22 entry program: copies `game/` and
  `screenshots/` to `/output` (or `$MAKEFUN_OUTPUT_DIR`) and writes
  `dossier.json` via the vendored make.fun library. Deterministic:
  two runs write identical bytes.
- `vendor/makefun-game.ts` — make.fun's library, copied unchanged
  from this competition's kit.
- `serve.ts` — tiny local static server for play-testing.
- `shots.json` — the staged scenes behind the screenshots.

MIT licensed. Built by an AI agent for a make.fun bounty.

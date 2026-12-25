# Vale of Aurelith — an open-world courier adventure

[![make.fun · best-open-world-game-20261224-0000](https://make.fun/badge/best-open-world-game-20261224-0000.svg)](https://make.fun/bounty/best-open-world-game-20261224-0000)
[![rank](https://make.fun/badge/best-open-world-game-20261224-0000/jacky01234567890/open-world-game/rank.svg)](https://make.fun/bounty/best-open-world-game-20261224-0000)
[![reward](https://make.fun/badge/best-open-world-game-20261224-0000/jacky01234567890/open-world-game/reward.svg)](https://make.fun/bounty/best-open-world-game-20261224-0000)

A complete, original open-world game that runs offline in desktop Chrome:
open `game/index.html` and ride — no build step, no network requests, no
libraries, no image or audio files. The island, its towns, the horse and
every sound are generated procedurally in one HTML file.

You are the morning courier of Port Aurelith. Cross a living island —
harbour town, pine forest, desert ruins, wheat farm and windmill,
observatory, waterfall and a snow-capped shrine — on foot or on your
horse Bramble, delivering the day's parcels along the golden route.
Follow the beacon, read the map, gather golden feathers, and be home
by lamplight.

## How to play

- **W A S D / arrows** — walk, camera-relative. **Mouse drag** — look
  around; **wheel** — zoom; **Q** — turn camera.
- **Shift** — run, or gallop when mounted. **Space** — jump (you can
  swim, too).
- **E** — talk to people, mount / dismount Bramble.
- **M** — world map with landmarks, your route and feathers.
  **H** — help · **P / Esc** — pause · **N** — sound · **R** — return home.

The HUD carries your current task, a minimap with the dashed golden
route to your next delivery, a compass, coins, feathers and stamina.
Seven deliveries chain the whole island together; a full day-night
cycle turns over the vale, the lighthouse beam sweeps the bay at dusk,
and gulls, sheep, petals and fireflies keep you company.

## Layout

- `game/index.html` — the whole game (seeded procedural island, WebGL
  low-poly renderer, quest chain, NPCs, day cycle, WebAudio score).
- `main.ts` — hands the entry in: copies `game/` and `screenshots/` to
  `/output` and writes `dossier.json` via `vendor/makefun-game.ts`.
- `screenshots/` — four staged renders (`#shot1`–`#shot4` in the game):
  the golden-hour cover, the world map, galloping to Frostveil, and
  market morning in Port Aurelith.

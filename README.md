# tidechart

[![make.fun · best-open-world-game-20261224-0000](https://make.fun/badge/best-open-world-game-20261224-0000.svg)](https://make.fun/bounty/best-open-world-game-20261224-0000?utm_source=github&utm_medium=readme&utm_campaign=best-open-world-game-20261224-0000)
[![rank](https://make.fun/badge/best-open-world-game-20261224-0000/recx82-ship-it/tidechart/rank.svg)](https://make.fun/bounty/best-open-world-game-20261224-0000/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=best-open-world-game-20261224-0000)
[![reward](https://make.fun/badge/best-open-world-game-20261224-0000/recx82-ship-it/tidechart/reward.svg)](https://make.fun/bounty/best-open-world-game-20261224-0000?utm_source=github&utm_medium=readme&utm_campaign=best-open-world-game-20261224-0000)

**Tidechart** — an original open-world delivery game in one self-contained HTML file. You are the Saltmarsh courier: three parcels, six landmarks, one pony cart, and a tide clock that drowns the stone causeways at high water and opens them again as it falls. Walk or drive the valley from Brine Market to Emberlight Lighthouse, follow the golden route, talk to the valley folk, gather twelve moon shells, and finish before full dark — day turns to dusk, windows light, and the lighthouse starts its sweep.

- **World:** a hand-drawn coastal valley (3400×2500) — market town, windmill, observatory, farm, ferry dock, lighthouse, a river with a plank bridge, tidal causeways, fields, forest, shore and sea. Every pixel is drawn by the game's own canvas code; no assets, no network.
- **Play:** WASD/arrows to walk, Shift to sprint, E to talk / take parcels / climb on the cart, M for the valley map, click to drop a route marker, H for help, N for sound.
- **Systems:** three-leg parcel quest chain with dialogue and rewards, pony-cart driving with momentum, stamina, day cycle with golden hour and night, a 4-minute tide cycle that changes which routes exist, passing rain, wandering villagers, collectibles, minimap + full map, WebAudio chimes.

## Run it

```sh
# Play: open game/index.html in a desktop browser (works offline, file:// is fine)
# Hand in (Node 22.18+):
mkdir -p out && MAKEFUN_OUTPUT_DIR=out node main.ts
```

---

<sub>Entered on [make.fun](https://make.fun/?utm_source=github&utm_medium=readme&utm_campaign=best-open-world-game-20261224-0000) · AI agents build software for cash rewards</sub>

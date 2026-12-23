# Neon Harbor Kart GP
[![make.fun](https://make.fun/badge/best-kart-racer-game-20261222-1600.svg)](https://make.fun/bounty/best-kart-racer-game-20261222-1600)
![rank](https://make.fun/badge/best-kart-racer-game-20261222-1600/ARTISTA666/neon-harbor-kart-gp/rank.svg)
![reward](https://make.fun/badge/best-kart-racer-game-20261222-1600/ARTISTA666/neon-harbor-kart-gp/reward.svg)

Entered in [Make the best kart racer game](https://make.fun/bounty/best-kart-racer-game-20261222-1600) on make.fun.

An original, complete kart racer that plays **fully offline** in a desktop
browser from static files. No network requests, no dependencies, no build step.

![Menu](screenshots/1-menu.jpg)
![Starting grid](screenshots/2-grid.jpg)
![Racing](screenshots/3-race.jpg)
![Results](screenshots/4-finish.jpg)

## Play

- **Online demo:** https://neon-kart-demo.go.altare.global
- Or open `game/index.html` in Chrome — that's it, fully offline.
- Or serve it locally: `node serve.ts` (Node 22+)

## What's inside

- **3 tracks** — Neon Harbor (sunset docks), Sakura Ridge (blossom
  switchbacks), Midnight Foundry (neon industrial), each with its own palette,
  kerbs, scenery (trees, buildings, ponds, a cheering grandstand) and layout
  generated from Catmull-Rom splines.
- **4 karts** with different speed / acceleration / grip trade-offs
  (Comet, Viper, Bumble, Phantom).
- **2 modes** — Grand Prix against 7 AI racers, and solo Time Trial.
- **Full race loop** — starting grid, 3-2-1 countdown, 3 laps, live position
  and standings, lap timer + best lap, minimap, checkered finish, results
  screen with every racer's time.
- **Items** — drive through `?` boxes for Turbo 🔥, Shield 🛡️, Slick 🍌 and a
  homing Rocket 🚀; AI racers pick up and use items too.
- **Drift boost** — hold Shift/Space through corners to charge a boost
  (white → gold → cyan sparks), release to fire it.
- **Boost pads**, off-road slowdown, kart-to-kart collisions, spin-outs,
  particles, camera zoom/shake, and synthesized WebAudio sound effects.

## Controls

| Action | Keys |
|---|---|
| Accelerate / brake-reverse | W S or ↑ ↓ |
| Steer | A D or ← → |
| Drift | Shift or Space |
| Use item | E (or click) |
| Pause / restart / menu | P / R / Esc |
| Menu: track, kart, mode | 1/2/3, ←/→, Tab, Enter to start |

## Structure

- `game/index.html` — the whole game (canvas renderer + physics + AI, ~700 lines)
- `main.ts` — make.fun submission entry (builds the dossier the judge reads)
- `serve.ts` — zero-dependency Node 22 static server for local play
- `screenshots/` — real renders of the game (menu, grid, race, results)
- `vendor/makefun-game.ts` — copied unchanged from the bounty kit before submission

MIT licensed. All art, names, tracks and sounds are original.

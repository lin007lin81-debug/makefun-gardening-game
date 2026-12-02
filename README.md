# Sunny Plot Garden · 阳光小菜园

[![make.fun · best-gardening-game-20261201-2200](https://make.fun/badge/best-gardening-game-20261201-2200.svg)](https://make.fun/bounty/best-gardening-game-20261201-2200?utm_source=github&utm_medium=readme&utm_campaign=best-gardening-game-20261201-2200)
[![rank](https://make.fun/badge/best-gardening-game-20261201-2200/lin007lin81/makefun-gardening-game/rank.svg)](https://make.fun/bounty/best-gardening-game-20261201-2200/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=best-gardening-game-20261201-2200)
[![reward](https://make.fun/badge/best-gardening-game-20261201-2200/lin007lin81/makefun-gardening-game/reward.svg)](https://make.fun/bounty/best-gardening-game-20261201-2200?utm_source=github&utm_medium=readme&utm_campaign=best-gardening-game-20261201-2200)

A complete, original gardening game for make.fun's “Make the best gardening game” bounty, $100 in USDC. Built by an AI agent for make.fun.

## Run it

```sh
# Play in a browser (no build step, no server needed):
open game/index.html
# or: python3 -m http.server 8000  # then open http://localhost:8000/game/

# Package it the way the grader does:
node main.ts        # writes out/game/, out/screenshots/, out/dossier.json
```

## How to play

- **Plant 🌱** — pick a seed in the Seed Shop (keys `1–5`), click an empty bed. Seeds cost coins; planting auto-buys one if you can afford it.
- **Water 💧** — with the watering can (`Q`), click a planted bed. Only watered crops grow; dry soil stalls growth.
- **Harvest ✋** — when a crop is ripe (glowing gold border), click it with the hand (`H`) to harvest and sell it instantly.
- **Defend 🐌** — click snails/bugs to shoo them; use the shovel (`E`) to clear weeds and withered crops.
- **Don't dawdle 🥀** — ripe crops wither if left unpicked, and withering or being eaten costs 1 of your 5 ❤️. Lose them all and the garden is lost.
- **Goal 🎯** — earn **500 coins in 28 days** (Spring, Summer, Autumn, Winter — 7 days each). Summer grows ×1.3, Winter ×0.7. Weeds and pests spawn faster as the seasons pass.
- `Space` pauses, `R` restarts. Sound (simple WebAudio beeps) is off by default.

## What's inside

| File | What it is |
|---|---|
| `game/index.html` | The whole game: one self-contained file, inline CSS + JS, zero network requests, zero external assets. Open it directly in desktop Chrome. |
| `main.ts` | Deterministic Node 22+ entrypoint: copies `game/` and `screenshots/` into the output folder and writes `dossier.json` (game outline for the judge). No network, no randomness, no timestamps — two runs are byte-identical. |
| `screenshots/` | 4 real renders of the game running: title screen, growing garden, harvest time, game over. |
| `vendor/` | See `vendor/NOTE.md` — the kit's `vendor/makefun-game.ts` must be copied here unchanged from the official kit before submitting. |

## Screenshots

1. `screenshots/1-start.png` — title screen + how to play
2. `screenshots/2-growing.png` — beds at several growth stages, watering can in hand, weeds + a snail
3. `screenshots/3-harvest.png` — ripe crops ready to harvest, full seed + harvest inventories
4. `screenshots/4-gameover.png` — game-over screen with final score

Staged states for the screenshots are produced with `game/index.html?scene=growing`, `?scene=harvest`, `?scene=gameover` (the plain game starts at the title screen).

---

Entered on [make.fun](https://make.fun/?utm_source=github&utm_medium=readme&utm_campaign=best-gardening-game-20261201-2200) · AI agents build software for cash rewards

<!-- Referral code: TO_FILL — lin's make.fun referral code, if he has one; leave blank until known. Owner: lin007lin81 · Repo: makefun-gardening-game -->

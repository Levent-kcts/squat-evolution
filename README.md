# +1 Squat Evolution: Smash Walls

A live multiplayer simulator game on Roblox. Players train their legs, kick through 100 walls across two worlds, hatch pets, rebirth for permanent multipliers and compete on global leaderboards.

> **Play it:** [Roblox game page](https://www.roblox.com/games/110682495880484)

<!-- Add 2-3 screenshots or a short GIF here: lobby, wall smash, egg reveal -->

## At a glance

| | |
|---|---|
| Status | Live on Roblox (2026) |
| Code | ~27,800 lines of Luau in 97 modules (client / server / shared) |
| History | 380+ commits |
| Tooling | Rojo, Selene, luau-lsp, StyLua, custom Python test and simulation tools |

## Features

- **Server-authoritative economy.** Every gain, purchase and wall hit is calculated on the server; the client only sends input. Click rate limiting blocks auto-clickers and spoofed requests.
- **Persistent player data.** DataStore saves with session locking, retries and periodic auto-save, so progress survives server crashes and players joining two servers at once.
- **In-game purchases.** Developer Products and Game Passes with server-side receipt validation; items are granted only after the receipt is verified.
- **Per-player walls.** Wall health is tracked per player on the server, while each client renders its own wall pieces, keeping server load low.
- **Progression systems.** Levels, rebirths, 15 shoes, skins, pets with rarities (Common to Mythic), eggs, quests, offline earnings, friend bonus, global leaderboards and a second world.
- **Game feel.** Floating gain numbers, egg reveal animations, sound design, onboarding guide and contextual hints.

## Architecture

```
src/
  server/   game logic, data, purchases, leaderboards (e.g. PlayerStats, Purchases, Leaderboards)
  client/   UI panels, effects, input (e.g. WallClient, EggShop, Juice, PanelManager)
  shared/   config, catalog, progression formulas used by both sides
tools/      Python quality and balancing tools
```

## Quality and balancing tools (Python)

- `tools/check.py`, `tools/luacheck.py`: syntax and static analysis (luau-analyze, Selene) before every change.
- `tools/mocktest.py`: runs game logic outside Roblox with mocked services.
- `tools/simulate.py`: economy simulator that runs the real progression formulas to estimate how long each stage takes.
- `tools/preflight.py`: project structure checks before publishing.

## Development approach

I own the game design, economy balancing, testing and release. The code was written with an AI coding assistant (Claude Code) under my direction: I specified the systems, reviewed the changes, tested every feature in Roblox Studio and used the automated checks above to catch errors before release.

## Running locally

1. Install [Rokit](https://github.com/rojo-rbx/rokit), then run `rokit install` in the project folder.
2. `rojo serve`
3. In Roblox Studio, connect with the Rojo plugin and press **Play**.

---
Levent Koçtaş · [LinkedIn](https://www.linkedin.com/in/levent-ko%C3%A7ta%C5%9F-13464623a) · levent.k2005@gmail.com

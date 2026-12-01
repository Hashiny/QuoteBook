# Roadmap

Each phase ends with something that works on its own. Later phases build on earlier ones but are never needed to make earlier ones useful.

## Phase 0: Core engine
**Goal:** a correct, tested, headless simulator.

- [ ] Seeded random number generator
- [ ] True-value process with jumps
- [ ] Noise and informed traders
- [ ] Matching with position limits
- [ ] Ledger: position, cash, mark-to-value P&L
- [ ] P&L attribution (spread, adverse selection, inventory)
- [ ] Property tests: attribution identity, position consistency, reproducibility

**Done when:** a session runs from the command line and prints a P&L breakdown, and all invariant tests pass.

## Phase 1: Playable single-player
**Goal:** anyone can open a link and play.

- [ ] Browser UI: set bid, ask and size each step
- [ ] Live charts: mid-quote, position, P&L
- [ ] Fill tape
- [ ] True value revealed at the end
- [ ] End-of-round report card with the attribution split
- [ ] Difficulty levels (informed share, volatility)
- [ ] Deployed as a static site

**Done when:** the game is public, plays with no login, and the report card explains why the player made or lost money.

## Phase 2: Strategy bots
**Goal:** four strategies, compared fairly.

- [ ] Common strategy interface
- [ ] Fixed spread
- [ ] Inventory skew
- [ ] Avellaneda–Stoikov
- [ ] Glosten–Milgrom Bayesian bot
- [ ] "Watch a bot play" mode in the web UI

**Done when:** each bot has unit tests for its quote formula and runs in the same engine as the human player.

## Phase 3: Experiments and results
**Goal:** real, reproducible findings in the README.

- [ ] Batch runner over seeds and parameter grids
- [ ] Main sweep: informed share from 0% to 60%
- [ ] Charts: Sharpe vs. informed share, attribution per strategy, inventory over time
- [ ] Results section in the README with seeds and parameters listed

**Done when:** every number in the README can be regenerated with one command.

## Phase 4: Competition
**Goal:** several market makers on one asset.

- [ ] Several makers quote at once; traders take the best price
- [ ] Spreads tighten under competition
- [ ] "You vs. the bots" mode and leaderboard

## Phase 5: Fermi Market
**Goal:** a real-time multiplayer estimation-trading game.

- [ ] WebSocket server with rooms and join codes
- [ ] Two-sided quotes, hit and lift, public tape
- [ ] Timed hints
- [ ] Settlement, P&L and calibration leaderboards
- [ ] Question bank with sourced answers
- [ ] Concurrency tests (two players, one quote)
- [ ] Deployed server

**Done when:** a group of friends can play a full game from their phones using a room code.

## Phase 6: Polish
- [ ] Demo GIF and screenshots in the README
- [ ] Architecture diagram
- [ ] Write-up of findings, including what didn't work
- [ ] Dice and card markets (for example, the sum of three dice with one revealed per minute)

## Suggested timeline

| Time available | Phases |
|---|---|
| 2 weeks | 0, 1, and the first two bots |
| 4–6 weeks | 0–3 |
| 8+ weeks | 0–6 |

A finished, polished smaller version is better than an unfinished larger one.

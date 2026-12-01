# Architecture

## Principles

1. **The engine is a pure library.** No UI, no network, no global state. Given a seed, parameters and a strategy, it returns a complete session record.
2. **One interface for every quoter.** Bots and the human player plug into the same `quote(state)` call, so their results are directly comparable.
3. **The server owns multiplayer state.** Clients send intents and render what the server broadcasts.
4. **Invariants are tests.** Accounting identities are checked on thousands of random sessions, not just a few examples.

## Modules

```
quote-book/
├── engine/
│   ├── rng          Seeded random number generator
│   ├── value        True-value process (random walk + jumps)
│   ├── flow         Noise, informed and momentum traders
│   ├── matching     Quote vs. trader matching, position limits
│   ├── ledger       Fills, position, cash, mark-to-value
│   ├── attribution  Spread / adverse selection / inventory split
│   ├── metrics      Sharpe, drawdown, fill rate, holding time
│   └── session      Runs one session step by step
├── strategies/
│   ├── fixed-spread
│   ├── inventory-skew
│   ├── avellaneda-stoikov
│   └── glosten-milgrom
├── experiments/
│   ├── runner       Many seeds × many parameter settings
│   ├── sweeps       Saved sweep definitions
│   └── report       Tables and charts for the README
├── web/             Single-player game (browser)
├── server/          Fermi Market WebSocket server
└── docs/
```

## Data flow

**Single-player and bots**

```
seed + params ─┐
               ├─> session ──step──> value ─> strategy.quote() ─> flow ─> matching ─> ledger
strategy ──────┘                                                                        │
                                                                                         v
                                                                     attribution + metrics
```

**Fermi Market**

```
client ──intent──> server (room state, validation, matching) ──broadcast──> all clients
```

## Planned stack

| Part | Choice | Reason |
|---|---|---|
| Language | TypeScript (strict) | One language for engine, browser and server |
| Engine tests | Vitest, plus property-based tests with fast-check | Fast, and good at random invariant testing |
| Web | Vite, with Canvas for live charts | Small bundle, no heavy framework needed |
| Multiplayer | Node.js with the `ws` library | Simple, well understood |
| Experiments | Node scripts writing CSV and charts | Reuses the engine directly |
| CI | GitHub Actions: type check, lint, tests | Every push is verified |
| Hosting | Static site for the game; a small Node host for the server | Demo works with no login |

## Testing plan

| Level | Examples |
|---|---|
| Unit | Matching respects position limits; jump process statistics; each strategy's quote formula |
| Property | Position equals the sum of fills; attribution components sum to total P&L; same seed gives the same session |
| Strategy | With zero informed flow, fixed spread earns roughly `h` per fill on average |
| Server | Two players hitting the same quote at once: exactly one trade happens |
| End to end | A scripted game of Fermi Market from join to settlement |

## Performance target

A 500-step session should run in well under a millisecond on a laptop, so a full sweep (13 settings × 1,000 seeds × 4 strategies) finishes in seconds.

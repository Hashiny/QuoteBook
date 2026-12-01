# QuoteBook

**A market-making simulator: quote bids and asks, survive informed traders, manage inventory, and track where your P&L really comes from.**

> **Status:** in design. This repository currently holds the design, model and roadmap. Implementation follows the plan in [docs/ROADMAP.md](docs/ROADMAP.md).

---

## What is market making?

A market maker doesn't bet on where a price is going. It continuously quotes a price to buy (the **bid**) and a price to sell (the **ask**), and earns the gap between them, the **spread**. The hard part is that some of the people trading with you know more than you do. When an informed trader hits your quote, it's usually because your quote was wrong. A good market maker learns from every fill, adjusts its prices, and keeps its inventory under control.

QuoteBook turns that problem into something you can play, automate and measure.

## Features

### Simulation engine
- Hidden **true value** that follows a random walk with occasional jumps (news events)
- Three kinds of order flow:
  - **Noise traders** who trade at random and give you volume
  - **Informed traders** who see the true value (plus some error) and only trade when your quote is mispriced
  - **Momentum traders** who chase recent price moves
- **Deterministic seeding**: the same seed reproduces the same session exactly
- Headless engine, separate from any UI, so thousands of sessions can run in batch

### P&L attribution
Total P&L is broken into three parts:

| Component | What it measures |
|---|---|
| **Spread capture** | What you earned for providing liquidity |
| **Adverse selection** | What informed traders took from you |
| **Inventory P&L** | Gains or losses from holding a position while the value moved |

See [docs/MODEL.md](docs/MODEL.md) for the exact definitions.

### Risk management
- Position limits and a max-loss stop
- Inventory skew: shift quotes away from your position to get back to flat
- Metrics: Sharpe ratio, max drawdown, fill rate, average holding time

### Strategy bots
| Bot | Idea |
|---|---|
| Fixed spread | Naive baseline: quote a constant width around a mid estimate |
| Inventory skew | Shift both quotes against the current position |
| Avellaneda–Stoikov | Reservation price and optimal spread from inventory, volatility and risk aversion |
| Glosten–Milgrom (Bayesian) | Update the estimate of true value after every fill; widen when flow looks informed |

Details in [docs/STRATEGIES.md](docs/STRATEGIES.md).

### Experiment harness
- Run every bot across thousands of seeded sessions
- Sweep parameters: share of informed traders, volatility, jump frequency, spread width
- Produce charts and summary tables for the [Results](#results) section

### Playable mode
- Quote against live order flow in the browser
- Live position and P&L chart, fill tape, true value revealed at the end of the round
- End-of-round report card using the P&L attribution
- Difficulty levels

### Fermi Market (multiplayer)
A real-time estimation-trading game. The host posts a question with a hidden answer, such as *"How many piano tuners are in Chicago?"*. Players make two-sided markets, others hit or lift them, hints arrive mid-round, and everything settles at the true answer. Players are ranked by P&L and by calibration.

Details in [docs/FERMI_MARKET.md](docs/FERMI_MARKET.md).

## Results

*To be filled in from the experiment harness. Every number here will come from a reproducible run with its seed range and parameters listed.*

Planned charts:
- Sharpe ratio vs. share of informed traders, per strategy
- P&L attribution per strategy (stacked bars)
- Inventory over time: fixed spread vs. inventory skew
- Bayesian bot's value estimate converging on the true value after fills

## Architecture

```
quote-book/
├── engine/        Pure simulation library: value process, order flow, matching, ledger, attribution
├── strategies/    Quoting bots behind a common interface
├── experiments/   Batch runner, parameter sweeps, chart output
├── web/           Single-player browser game
├── server/        Fermi Market real-time server (WebSockets)
└── docs/          Model, strategies, roadmap, scope
```

See [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md).

## Documentation

| Document | Contents |
|---|---|
| [MODEL.md](docs/MODEL.md) | Value process, order flow, matching rules, P&L attribution math |
| [STRATEGIES.md](docs/STRATEGIES.md) | Each bot, its parameters and expected behaviour |
| [FERMI_MARKET.md](docs/FERMI_MARKET.md) | Multiplayer game rules, scoring and protocol |
| [ARCHITECTURE.md](docs/ARCHITECTURE.md) | Modules, data flow, testing and deployment plan |
| [ROADMAP.md](docs/ROADMAP.md) | Phased build plan with milestones |
| [SCOPE.md](docs/SCOPE.md) | What is in scope, what is deliberately left out, and why |

## Design decisions

- **Discrete time steps instead of continuous time.** Easier to reason about, test and replay. Each step is one trading opportunity.
- **Simulated flow, not historical data.** The true value is known, so adverse selection can be measured exactly. That is impossible with real market data.
- **Engine has no UI dependencies.** The same code powers the game, the bots and the experiments.
- **Invariants are tested.** Position always equals the sum of fills, and the attribution components always sum to total P&L.

## References

- Avellaneda, M. and Stoikov, S. (2008). *High-frequency trading in a limit order book.* Quantitative Finance, 8(3).
- Glosten, L. and Milgrom, P. (1985). *Bid, ask and transaction prices in a specialist market with heterogeneously informed traders.* Journal of Financial Economics, 14(1).
- Kyle, A. (1985). *Continuous auctions and insider trading.* Econometrica, 53(6).

## License

[MIT](LICENSE)

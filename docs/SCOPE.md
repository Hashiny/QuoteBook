# Scope

QuoteBook goes deep on one idea, the economics of making markets, rather than wide across finance in general. This page records what is in scope, what is deliberately left out, and why.

## In scope

| Area | Why it belongs |
|---|---|
| Hidden true value with jumps | Makes adverse selection measurable, which real market data can't do |
| Informed vs. noise order flow | The central tension of market making |
| P&L attribution | Shows where money comes from, not just how much |
| Inventory and risk controls | Market makers are risk managers first |
| Strategies from the academic literature | Grounds the bots in established models |
| Reproducible experiments | Results anyone can regenerate and check |
| Playable browser mode | Anyone can understand the problem in a minute by playing |
| Fermi Market multiplayer | Estimation and trading under uncertainty, played live with friends |
| Tests on accounting invariants | Money logic has to be right |

## Deliberately out of scope

| Left out | Reason |
|---|---|
| Real money or connections to real exchanges | Adds risk and complexity and distracts from the model |
| Price-prediction machine learning | Market makers earn the spread and manage risk; they don't need to forecast prices |
| Crypto or blockchain features | Unrelated to the problem being studied |
| Full multi-level order book exchange | A large project of its own; a single quoted market shows the key ideas |
| Options, multiple assets, portfolios | Feature sprawl; listed as future work |
| Accounts and logins | The demo must be playable instantly |
| Unverified or cherry-picked results | Every reported number comes with its seeds and parameters, including results where strategies fail |

## Future work (only after the roadmap is complete)

- Several correlated assets and hedging between them
- A simple multi-level order book with queue priority
- Latency: what happens when quotes update slower than the flow
- Learned strategies (for example, reinforcement learning), compared against the analytic bots on the same seeds

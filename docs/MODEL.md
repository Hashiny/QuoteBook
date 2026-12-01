# Simulation Model

This document defines how a QuoteBook session works. The engine implements exactly these rules, and the tests check them.

## Time

A session is `T` discrete steps (default `T = 500`). At each step:

1. The true value moves.
2. The market maker posts a bid and an ask (with sizes).
3. Zero or more traders arrive and may trade against those quotes.
4. The ledger records fills and marks the position to the true value.

## True value

The hidden true value `V` follows a random walk with jumps:

```
V[t+1] = V[t] + σ · Z[t] + J[t]

Z[t] ~ Normal(0, 1)
J[t] = 0                    with probability 1 − λ
J[t] ~ Normal(0, σ_jump)    with probability λ
```

| Parameter | Meaning | Default |
|---|---|---|
| `V0` | Starting value | 100 |
| `σ` | Per-step volatility | 0.1 |
| `λ` | Jump probability per step | 0.01 |
| `σ_jump` | Jump size standard deviation | 2.0 |

The market maker never sees `V` during the session. It is revealed at the end.

## Order flow

Each step, traders arrive according to a Poisson process with rate `μ` (default 1.0). Each arrival is one of three types:

| Type | Share | Behaviour |
|---|---|---|
| **Noise** | `1 − α − β` | Buys or sells with equal probability, regardless of price |
| **Informed** | `α` | Observes `V + ε`, with `ε ~ Normal(0, σ_signal)`. Buys if the ask is below its estimate, sells if the bid is above it, otherwise does nothing |
| **Momentum** | `β` | Buys if the last `k` mid-quotes rose, sells if they fell |

`α` (informed share) is the most important difficulty knob. At `α = 0` market making is free money. As `α` rises, a fixed spread stops being profitable.

## Matching

- A buyer trades at the market maker's **ask**. A seller trades at the **bid**.
- Each trade is one unit, up to the quoted size.
- If the market maker's position would exceed the position limit `Q_max`, that side is not filled.
- No partial or hidden liquidity. The market maker is the only liquidity provider in single-player mode. Multi-maker competition is a later phase (see the roadmap).

## Ledger

For each fill `i`, record: step, side (`+1` the maker bought, `−1` the maker sold), price `p_i`, the true value at that moment `V_i`, the mid-quote `m_i = (bid + ask) / 2`, and the trader type (kept for analysis only; the strategy never sees it).

- Position: `q[t] = Σ side_i` over fills up to `t`
- Cash: `c[t] = −Σ side_i · p_i`
- Mark-to-value P&L: `PnL[t] = c[t] + q[t] · V[t]`

## P&L attribution

Total P&L is split into three parts that always sum to the total.

### Spread capture
What each trade earned relative to the maker's own mid-quote:

```
Spread[i] = side_i · (m_i − p_i)
```

Always positive when the quotes are on the right sides of the mid.

### Adverse selection
How far the maker's mid was from the true value at the moment of the trade:

```
Adverse[i] = side_i · (V_i − m_i)
```

Negative when informed traders pick off a stale quote. Spread plus adverse selection for a trade equals `side_i · (V_i − p_i)`, which is the trade's instant edge against the true value.

### Inventory P&L
Gains or losses from holding the position while `V` moves:

```
Inventory[t] = q[t−1] · (V[t] − V[t−1])
```

### Identity
```
PnL[T] = Σ Spread[i] + Σ Adverse[i] + Σ Inventory[t]
```

This identity is enforced by a property test on random sessions.

## Risk metrics

| Metric | Definition |
|---|---|
| Sharpe ratio | Mean of per-step P&L changes divided by their standard deviation, scaled by √T |
| Max drawdown | Largest peak-to-trough fall in `PnL[t]` |
| Fill rate | Fills divided by trader arrivals |
| Average absolute inventory | Mean of `|q[t]|` |
| Holding time | Average steps between a position opening and returning to flat |

## Reproducibility

Every random draw comes from one seeded generator. A session is fully determined by `(seed, parameters, strategy)`, so any result in the README can be regenerated exactly.

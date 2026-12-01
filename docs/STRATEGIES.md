# Strategies

Every bot implements the same interface. At each step it receives what a real market maker would know (its position, cash, its own past quotes and its fills) and returns a quote. It never sees the true value or the type of trader it traded with.

```
quote(state) -> { bid, ask, bidSize, askSize }

state = {
  step, position, cash,
  lastQuote, fills,       // this maker's own history only
  params                  // session parameters a maker would plausibly know (σ, Q_max)
}
```

## 1. Fixed spread (baseline)

Quote a constant half-width `h` around a mid estimate. The mid is moved slightly toward the side of the last fill.

```
mid  = last mid + κ · (last fill side)
bid  = mid − h
ask  = mid + h
```

**Expected behaviour:** profitable when flow is mostly noise, loses steadily as the informed share `α` grows, and builds up large inventory after trends.

## 2. Inventory skew

The same as fixed spread, but both quotes move against the current position so the bot drifts back toward flat:

```
skew = −γ · position
bid  = mid − h + skew
ask  = mid + h + skew
```

**Expected behaviour:** smaller inventory swings and lower drawdown than the baseline, for a small cost in spread capture.

## 3. Avellaneda–Stoikov

From Avellaneda and Stoikov (2008). The bot computes a **reservation price** (the price at which it is indifferent to holding more inventory) and an optimal total spread:

```
r      = s − q · γ · σ² · (T − t)
δ      = γ · σ² · (T − t) + (2 / γ) · ln(1 + γ / k)
bid    = r − δ / 2
ask    = r + δ / 2
```

| Symbol | Meaning |
|---|---|
| `s` | Current mid estimate |
| `q` | Position |
| `γ` | Risk aversion |
| `σ` | Volatility |
| `T − t` | Steps remaining |
| `k` | Order arrival intensity decay with distance from mid |

**Expected behaviour:** inventory control that tightens near the end of the session, and spreads that widen with volatility.

## 4. Glosten–Milgrom (Bayesian)

Based on Glosten and Milgrom (1985). The bot keeps a belief about the true value, a mean `μ` and a variance `v`, and treats every fill as evidence:

- A **buy** at the ask is more likely when the true value is high, so `μ` moves up.
- A **sell** at the bid is more likely when the true value is low, so `μ` moves down.
- The size of the update depends on how much informed flow the bot believes is present (`α̂`).

Between fills, `v` grows by `σ²` per step because the true value keeps moving.

The bot then sets quotes so that, given its belief, the expected loss to informed traders is covered by the gain from noise traders. With more suspected informed flow, the spread is wider.

**Expected behaviour:** smaller adverse-selection losses than every other bot, especially at high `α`. Its value estimate should visibly track the true value after a run of one-sided fills.

## 5. Human player

The playable mode wraps a person in the same interface. Their results go through the same attribution and appear on the same charts as the bots.

## Comparison plan

The experiment harness runs every strategy on the same seeds and reports:

| Metric | Purpose |
|---|---|
| Mean and standard deviation of P&L | Profitability and consistency |
| Sharpe ratio | Risk-adjusted return |
| Spread / adverse / inventory split | Where profit comes from |
| Max drawdown | Worst case |
| Average absolute inventory | Risk taken |

Main sweep: informed share `α` from 0% to 60% in steps of 5%, 1,000 seeds per point.

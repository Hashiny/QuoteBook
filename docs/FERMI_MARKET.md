# Fermi Market

Fermi Market is QuoteBook's multiplayer mode: a real-time trading game on estimation questions. Nobody knows the answer, everyone has an opinion, and prices should move toward the truth as players trade.

## How a round works

1. **Question.** The host picks a question with a known, sourced answer. Example: *"How many piano tuners work in Chicago?"*
2. **Quoting.** Any player can post a two-sided market: *"I'll buy at 120, sell at 180."* Each quote is for a fixed contract size.
3. **Trading.** Other players can **hit** a bid (sell to it) or **lift** an offer (buy from it). Trades are public on the tape.
4. **Hints.** Partway through the round, the host reveals a hint, such as *"Chicago has about 2.7 million people."* Good traders update their quotes.
5. **Settlement.** The round ends and the true answer is revealed. Every contract settles at that value.

## Rules

| Rule | Value |
|---|---|
| Players per room | 2–10 |
| Round length | 3–5 minutes |
| Contract size | 1 unit, settling at the true answer |
| Max spread | Set by the host (for example, width ≤ 20% of the bid), so players can't post useless markets |
| Position limit | ±10 contracts per player |
| Hints | 0–2 per round, at set times |

## Scoring

Two leaderboards per game:

- **P&L:** total settlement profit across rounds.
- **Calibration:** each player's mid-quote just before settlement is scored on how close it is to the answer (log-ratio error). This rewards good estimates even from players who traded little.

## Question bank

Each question stores:

```
{
  "question": "How many piano tuners work in Chicago?",
  "answer": 290,
  "unit": "people",
  "source": "<citation for the answer>",
  "hints": ["Chicago has about 2.7 million people", "..."],
  "category": "Fermi"
}
```

Answers must come from a citable source. Categories include Fermi estimates, geography, science and dice/card puzzles (for example, *"sum of three dice, one revealed per minute"*), where the answer is random but the expected value can be reasoned about.

## Real-time protocol

Clients and server talk over WebSockets. The server holds the authoritative game state, and clients only send intents.

| Message (client → server) | Payload |
|---|---|
| `join` | room code, display name |
| `quote` | bid, ask |
| `cancel` | — |
| `hit` / `lift` | target player |

| Message (server → client) | Payload |
|---|---|
| `state` | full room snapshot (on join or reconnect) |
| `quote_update` | player, bid, ask |
| `trade` | buyer, seller, price, time |
| `hint` | hint text |
| `settle` | answer, per-player P&L, calibration scores |

Server rules: validate every message, reject trades on stale quotes (each quote carries a version number), and process messages for a room one at a time so two players can't both trade on the same quote.

## Out of scope for the first version

- Accounts and persistent profiles (rooms use display names only)
- Spectator mode
- Partial fills or multi-level order books
- Real money of any kind

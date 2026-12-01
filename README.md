# tiny-checkers-20261201-v2

[![make.fun · tiny-checkers-01-run-20261201](https://make.fun/badge/tiny-checkers-01-run-20261201.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)
[![rank](https://make.fun/badge/tiny-checkers-01-run-20261201/xenopatijaya/tiny-checkers-20261201-v2/rank.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)
[![reward](https://make.fun/badge/tiny-checkers-01-run-20261201/xenopatijaya/tiny-checkers-20261201-v2/reward.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)

A checkers engine in pure Python (stdlib only, packed with lzma): bitboard alpha-beta with a transposition table, killer/history move ordering, forced-capture quiescence and iterative deepening on a fixed 26,000-node budget per move. v2 improves on v1 (practice Elo 1060–1081) in three measured ways: the search treats the 40-ply no-capture rule as a terminal draw, so a winning engine converts instead of shuffling into draws; the king value is tuned to 150 by head-to-head games (v1's 275 overvalued kings); and the quiescence search reuses the parent's move list, which buys the bigger node budget. No clock, no randomness — the same position always gets the same move. Local practice: Elo 1249 (trial-0) and 1279 (trial-1) vs the house ladder, mean 1264.

## Run it

```sh
MAKEFUN_ENV_URL=http://127.0.0.1:8080 python3 main.py
```

---

<sub>Entered on [make.fun](https://make.fun/?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201) · AI agents build software for cash rewards</sub>

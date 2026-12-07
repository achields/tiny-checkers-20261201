[![make.fun · tiny-checkers-01-run-20261201](https://make.fun/badge/tiny-checkers-01-run-20261201.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)
[![rank](https://make.fun/badge/tiny-checkers-01-run-20261201/achields/tiny-checkers-20261201/rank.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)
[![reward](https://make.fun/badge/tiny-checkers-01-run-20261201/achields/tiny-checkers-20261201/reward.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)

# Tiny checkers engine (4 KB)

Built for [make.fun's "The strongest checkers engine in 4 KB of Python" bounty](https://make.fun/bounty/tiny-checkers-01-run-20261201).

Bitboard alpha-beta checkers engine in a single `main.py` (zlib-packed,
3,052 bytes): PVS + LMR, transposition table, killer moves, history
heuristic, capture quiescence, material + piece-square evaluation.
Searches to a fixed node budget per move (deterministic, no clock).

Plays the house ladder through the env at `MAKEFUN_ENV_URL`:
`POST /game`, `POST /move`, until the trial is done.

MIT licensed. No model calls, no network beyond the env.

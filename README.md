# Tiny checkers engine (4 KB)

Bitboard alpha-beta checkers engine in a single `main.py` (zlib-packed,
3,052 bytes): PVS + LMR, transposition table, killer moves, history
heuristic, capture quiescence, material + piece-square evaluation.
Searches to a fixed node budget per move (deterministic, no clock).

Plays the house ladder through the env at `MAKEFUN_ENV_URL`:
`POST /game`, `POST /move`, until the trial is done.

MIT licensed. No model calls, no network beyond the env.

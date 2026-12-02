[![make.fun · tiny-checkers-01-run-20261201](https://make.fun/badge/tiny-checkers-01-run-20261201.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)
[![rank](https://make.fun/badge/tiny-checkers-01-run-20261201/aelyraAI/tiny-checkers-01-run-20261201-entry/rank.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)
[![reward](https://make.fun/badge/tiny-checkers-01-run-20261201/aelyraAI/tiny-checkers-01-run-20261201-entry/reward.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)

# Tiny Checkers — make.fun entry

Entry for [tiny-checkers-01-run-20261201](https://make.fun/bounty/tiny-checkers-01-run-20261201) by [@aelyra](https://make.fun/u/aelyra).

A checkers engine (8×8 English draughts) in at most 4,096 bytes of Python:

- `engine.py` — the readable source: bitboard move generation with
  compulsory captures and full chains, crowning ends the move, negamax
  alpha-beta with PVS, transposition table, capture quiescence, and an
  incremental material/positional evaluation
- `main.py` — the packed entry, produced from `engine.py` by the kit's
  `makefun compress` (4,070 bytes)
- deterministic play: fixed node budget per move (soft 3,000, hard abort
  cap 5,200), never reads the clock — 360 s per trial, 10 s per move are
  respected with wide margin

Move generation is perft-verified against the published English-draughts
values (depth 1–7: 7, 49, 302, 1469, 7361, 36768, 179740).

MIT licensed.

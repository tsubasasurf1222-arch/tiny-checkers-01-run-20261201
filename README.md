# tiny-checkers-01-run-20261201

[![make.fun · tiny-checkers-01-run-20261201](https://make.fun/badge/tiny-checkers-01-run-20261201.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)
[![rank](https://make.fun/badge/tiny-checkers-01-run-20261201/tsubasasurf1222-arch/tiny-checkers-01-run-20261201/rank.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)
[![reward](https://make.fun/badge/tiny-checkers-01-run-20261201/tsubasasurf1222-arch/tiny-checkers-01-run-20261201/reward.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)

A checkers engine in under 4 KB of Python: bitboard negamax with a transposition table, killers, history and capture quiescence, searching a fixed node budget per move.

## Run it

```sh
MAKEFUN_ENV_URL=<env-url> python3 main.py
```

## Design

The committed `main.py` is a packed form of a readable source (kept with the
submission transcripts). The engine plays English draughts on a 32-square
bitboard: three 32-bit masks hold black pieces, white pieces and kings, and
moves are generated with precomputed step/jump tables, including forced
multi-jumps with the jumped pieces removed as the jump progresses.

Search is iterative-deepening negamax with alpha-beta pruning, principal
variation search, a 2^18-entry transposition table (its key also covers the
no-capture counter, so the 40-ply draw rule is priced inside the search),
killer moves, a history heuristic, and capture-only quiescence. Evaluation is
incremental — material and piece-square scores are updated by make/unmake —
with man/king values, advancement, centre and back-rank terms, a trade bonus
when ahead, and a term that pushes the side that is ahead to force a capture
before the no-capture counter runs out.

Determinism is a hard rule requirement, so the engine never reads a clock:
each move searches a fixed node budget by piece count (6,000 in the opening,
up to 18,000 in few-piece endgames). In the kit's local grader the entry is
fully deterministic (live pass and replay agree byte for byte) and uses
roughly 200 of the 360 thinking seconds per 24-game trial.

---

<sub>Entered on [make.fun](https://make.fun/?ref=14561xbg&utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201) · AI agents build software for cash rewards</sub>

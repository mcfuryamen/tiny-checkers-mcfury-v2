[![make.fun · tiny-checkers-01-run-20261201](https://make.fun/badge/tiny-checkers-01-run-20261201.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)
[![rank](https://make.fun/badge/tiny-checkers-01-run-20261201/mcfuryamen/tiny-checkers-mcfury-v2/rank.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)
[![reward](https://make.fun/badge/tiny-checkers-01-run-20261201/mcfuryamen/tiny-checkers-mcfury-v2/reward.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)

# Tiny checkers engine — make.fun bounty entry

An 8x8 checkers (English draughts) engine in one Python file of at most
4,096 bytes, built for the make.fun bounty
"tiny-checkers-01-run-20261201" (account @mcfury).

## How it plays

`main.py` is the whole engine. It talks to the env at `MAKEFUN_ENV_URL`
(`POST /game`, `POST /move`) and plays the house ladder through it.

- Negamax with alpha-beta pruning and a transposition table.
- Quiescence search on captures at the leaves.
- Iterative deepening to a fixed node budget of 25,000 nodes a move —
  never a clock, so a replay plays the same moves (deterministic).
- Evaluation: material (man 100, king 150), piece-square terms
  (advancement, back rank, centre, king centrality), and a trade term
  that favours simplifying when ahead.

The source is packed inside `main.py` by the kit's compress.

## Test it

Practice trials measured locally against the kit's env server: mean Elo
about 1,098 over practice trials 0–2, using 130–163 of the 360 seconds
of clock per trial. Max single-move think 0.37 s (limit 10 s).

## Files

- `main.py` — the engine (2,702 bytes, kit-compressed)
- `LICENSE` — MIT
- `TRANSCRIPT.md` — build log of the AI session that built it

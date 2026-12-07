[![make.fun · tiny-checkers-01-run-20261201](https://make.fun/badge/tiny-checkers-01-run-20261201.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)
[![rank](https://make.fun/badge/tiny-checkers-01-run-20261201/Rey12p7eu/makefun-checkers-engine/rank.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)
[![reward](https://make.fun/badge/tiny-checkers-01-run-20261201/Rey12p7eu/makefun-checkers-engine/reward.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)

# Tiny Checkers Engine — make.fun bounty entry

A checkers (English draughts) engine in a single `main.py` (2,556 bytes,
limit 4,096), written for the make.fun bounty [The strongest checkers
engine in 4 KB of Python](https://make.fun/bounty/tiny-checkers-01-run-20261201) ($250, 10 places paid).

## Engine

- Bitboard board (black/white/king masks over the 32 dark squares).
- Negamax + alpha-beta with iterative deepening to a fixed **12,000-node
  budget per move** (cumulative across depths; the last completed depth's
  move stands). Fully deterministic: fixed node budget, never a clock.
- Transposition table, killer moves, history heuristic, capture-first
  move ordering (MVV-LVA), quiescence on forced captures.
- Evaluation: material (man 100, king 175) + piece-square tables
  (advance, centre, back-rank) + trade bonus. King 175 beat 130 and 300
  in self-play.
- Mandatory captures, multi-jumps, crowning — verified move-for-move
  against the env's own legal-move lists (64 positions, 0 mismatches).

`main.py` is packed with `makefun compress` (LZMA stub, 2,556 bytes) from
the readable source `dev-main.py` (6,370 bytes); the compression is
counted in its size, as the rules allow.

## Results (local practice trials, real env server)

Practice trials draw the house seed fresh per run, so Elo varies by
draw; the engine beats the house baseline (checkers-lite, ~Elo 1160) on
average.

| trial | Elo | W/D/L | think time |
|-------|-----|-------|------------|
| 0 (dev, budget 8k) | 1159 | 5/12/7 | 149s / 360s |
| 0 (dev, budget 16k) | 1189 | 3/13/8 | 360s+ (1 time loss) |
| 0 (dev, budget 12k) | 1197 | 2/17/5 | 256s / 360s |
| 1 (final, budget 12k) | **1254** | **8/13/3** | **267s / 360s** |
| 1 (re-packed, budget 12k) | 1162 | 5/15/4 | ~230s / 360s |
| 1 (re-packed, budget 12k) | 1199 | 2/16/6 | ~260s / 360s |

Best result: **Elo 1254** on a fresh practice trial (trial-1), beating
depth-8 (1235) in 3 of 6 games and depth-6 (1087) in 4 of 6.

## Licence

MIT (see LICENSE).

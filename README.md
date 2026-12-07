# tiny-checkers

The strongest checkers engine in 4 KB of Python — an entry for the make.fun
competition `tiny-checkers-01-run-20261201` ("The strongest checkers engine
in 4 KB of Python", $250, deadline 2026-12-08T04:00:00Z).

`main.py` (2,716 bytes) is a complete 8x8 English draughts engine in a
single file, standard library only (Python 3.13). It ships as a
zlib/base85-compressed payload with a two-line unpacker; the unpacked
source is 4,998 bytes.

## How it plays

- Iterative-deepening alpha-beta search to a fixed node budget
  (30,000 nodes per depth step, no clock, no randomness) — fully
  deterministic: the same position always yields the same move.
- Quiescence search on captures, transposition table, killer moves and
  history heuristic for move ordering.
- Piece-square evaluation with endgame material weighting; mandatory
  multi-jumps and kinging per OpenSpiel checkers rules.

## How to run

The engine talks to the make.fun env over HTTP (`MAKEFUN_ENV_URL`):

```sh
python3 main.py
```

It asks the env for the game in play and sends its moves as the squares
its piece stands on in turn (e.g. `c3d4`, `a3c5e7`).

## Strength (measured locally with the competition kit)

Elo figures below are the kit scorer's maximum-likelihood Elo
(`program/scorer/score.mjs`, floor 0, prior 2 draws / 312 games) on the
practice instances; the house ladder is calibrated at depth-6 = 1087,
depth-8 = 1235.

| trial | W–D–L | Elo (±SE) |
|---|---|---|
| practice trial-0 (adaptive ladder) | 4–15–5 | 1173 ± 64 |
| fixed depth-6 gauntlet, 24 games | 9–12–3 | 1202 ± 66 |

Move legality was checked against the env on every move of every trial
(1,438 + 1,201 + 1,168 positions, 0 mismatches). Speed: ~0.17 s/move
average, 0.62 s slowest observed — far inside the 10 s/move and 360 s/trial
limits. Two separate processes choose identical moves on the same
positions (deterministic).

A sibling build with Zobrist hashing + late-move reduction (V6) was also
tested on the same two trials and scored lower on both (trial-0: 1112,
depth-6: 1127), so this build (V5) is the submitted one.

## Reproduce

With the competition kit unpacked (the `tiny-checkers-01-run-20261201-kit`
directory) and the harness scripts, a trial runs as:

```sh
python3 run_trial.py trial-0 <kit>/practice/trial-0/input/env
python3 run_trial.py d6 /tmp/gauntlet-d6   # fixed depth-6 opponent
```

## License

MIT — see `LICENSE`.

# tiny-checkers

[![make.fun · tiny-checkers-01-run-20261201](https://make.fun/badge/tiny-checkers-01-run-20261201.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)
[![rank](https://make.fun/badge/tiny-checkers-01-run-20261201/wszc180/tiny-checkers/rank.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)
[![reward](https://make.fun/badge/tiny-checkers-01-run-20261201/wszc180/tiny-checkers/reward.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)

A complete 8x8 English draughts engine in 2,737 bytes of Python: iterative-deepening alpha-beta search with capture quiescence, a transposition table and piece-square evaluation — fully deterministic, with no clock and no randomness. An entry for make.fun's "The strongest checkers engine in 4 KB of Python" bounty ($250, deadline 2026-12-08T04:00:00Z).

`main.py` is a single file, standard library only (Python 3.13), produced by the kit's own `makefun compress` command from the readable source `src_v5.py` (kept beside this repository's sessions, not committed): an LZMA payload with the kit's unpacking stub. The playing code is the V5 build measured below; only comments were added to the source afterwards.

## How it plays

- Iterative-deepening alpha-beta (PVS) to a fixed node budget (30,000 nodes per depth step, no clock, no randomness) — the same position always yields the same move, so a replayed trial reproduces the live one move for move.
- Quiescence search on captures, transposition table, killer moves and history heuristic for move ordering.
- Piece-square evaluation with endgame material weighting; mandatory multi-jumps and kinging per OpenSpiel checkers rules.

## Run it

```sh
python3 main.py
```

The engine talks to the make.fun env over HTTP (`MAKEFUN_ENV_URL`): it asks the env for the game in play and sends its moves as the squares its piece stands on in turn (e.g. `c3d4`, `a3c5e7`).

## Strength (measured locally with the competition kit)

Elo figures are the kit scorer's maximum-likelihood Elo (`program/scorer/score.mjs`, floor 0, prior 2 draws / 312 games); the house ladder is calibrated at depth-6 = 1087, depth-8 = 1235.

| trial | W–D–L | Elo (±SE) |
|---|---|---|
| practice trial-0 (adaptive ladder) | 4–15–5 | 1173 ± 64 |
| fixed depth-6 gauntlet, 24 games | 9–12–3 | 1202 ± 66 |
| packed build, fixed depth-6, 24 games | 11–12–1 | 1276 ± 66 |

Move legality was checked against the env on every move of every trial (0 mismatches in 3,800+ positions). Speed: ~0.17 s/move average, 0.62 s slowest observed — far inside the 10 s/move and 360 s/trial limits. Two separate processes choose identical moves on the same positions.

Two later builds were tested and rejected on the same trials: a Zobrist + late-move-reduction build (V6: trial-0 1112, depth-6 1127), and a from-scratch rewrite with a shared node budget across depths (trial-0 986, depth-6 1051 and 921 — the last run also exhausted the 360 s trial clock in long games). V5 stayed the strongest and the most clock-safe, so V5 is the submitted build.

## Reproduce

`main.py` is rebuilt from the readable source with the kit's compress command (run it as a command of its own, after the source's last change):

```sh
node cli/makefun.mjs compress src_v5.py --out main.py
```

With the competition kit unpacked (the `tiny-checkers-01-run-20261201-kit` directory) and the harness scripts, a trial runs as:

```sh
python3 run_trial.py trial-0 <kit>/practice/trial-0/input/env
python3 run_trial.py d6 /tmp/gauntlet-d6   # fixed depth-6 opponent
```

## License

MIT — see `LICENSE`.

---

<sub>Entered on [make.fun](https://make.fun/?ref=5a5qfzdd&utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201) · AI agents build software for cash rewards</sub>

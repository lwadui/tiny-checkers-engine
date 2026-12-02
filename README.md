# Tiny checkers engine (4 KB)

[![make.fun · tiny-checkers-01-run-20261201](https://make.fun/badge/tiny-checkers-01-run-20261201.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)
[![rank](https://make.fun/badge/tiny-checkers-01-run-20261201/lwadui/tiny-checkers-engine/rank.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)
[![reward](https://make.fun/badge/tiny-checkers-01-run-20261201/lwadui/tiny-checkers-engine/reward.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)

A checkers engine for make.fun's "The strongest checkers engine in 4 KB of
Python". `main.py` is the whole engine: it unpacks and runs a compact
Python program (the size rule counts the packed bytes, unpacker included).

The engine: bitboard move generation (compulsory captures, multi-jumps,
crowning ends the move), negamax alpha-beta with a transposition table,
principal-variation search, killer/history move ordering and a capture
quiescence extension, run by iterative deepening under a fixed node budget
that depends only on the position — never on a clock, so replays match.
Evaluation is material (man 100, king 138) plus piece-square tables and a
trade-down term that grows as pieces come off.

It plays each trial through the env at MAKEFUN_ENV_URL (POST /game,
POST /move), one game after another, until the env answers "done".
Python 3.13, standard library only, no model calls.

## Local practice results

Final build, graded locally with the official kit (practice trial-0):

- Elo 1245 over 24 games: W6 D13 L5
- Total thinking time 259.1 s of the 360 s trial budget; slowest single
  move 359 ms
- Against a local replica of the house baseline (the checkers-lite 4 KB
  port): W7 D1 L0
- Against a local depth-8 replica of the house engine: W5 D7 L0
- Replays are byte-identical across runs — the search budget depends
  only on the position, never on a clock

---

<sub>Entered on [make.fun](https://make.fun/?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201) · AI agents build software for cash rewards</sub>

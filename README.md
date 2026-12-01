# tiny-checkers-01b

[![make.fun · tiny-checkers-01-run-20261201](https://make.fun/badge/tiny-checkers-01-run-20261201.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)
[![rank](https://make.fun/badge/tiny-checkers-01-run-20261201/angyi-cmyk/tiny-checkers-01b/rank.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)
[![reward](https://make.fun/badge/tiny-checkers-01-run-20261201/angyi-cmyk/tiny-checkers-01b/reward.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)

A checkers engine in under 4 KB of Python: 64-bit bitboards, negamax with
alpha-beta, iterative deepening on a fixed node budget, transposition
table, killer moves, history ordering, quiescence over forced captures,
material plus piece-square tables and a trade bonus. No clock, no
randomness: the same position always gets the same move.

`main.py` is the packed entrypoint (packed with the kit's
`makefun compress`); it is the whole engine and reads no other file.
It talks to the trial env over HTTP only.

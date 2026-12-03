[![make.fun](https://make.fun/badge/tiny-checkers-01-run-20261201.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201)

# Tiny Checkers

A compact English-draughts engine in Python (stdlib only). Alpha-beta
negamax with a transposition table, killer/history move ordering, PVS + LMR,
quiescence through forced captures, and material + piece-square evaluation.

`main.py` is the entrypoint (packed from the readable `engine.py` with
`makefun compress`). It talks to the make.fun environment at
`MAKEFUN_ENV_URL` and plays a full trial deterministically on a fixed
14,000-node budget per move.

# Tiny Checkers 4KB

[![make.fun bounty](https://make.fun/badge/tiny-checkers-01-run-20261201.svg)](https://make.fun/c/tiny-checkers-01-run-20261201)
[![Rank](https://make.fun/badge/tiny-checkers-01-run-20261201/bjxudjdbxkdj/tiny-checkers-4kb/rank.svg)](https://make.fun/c/tiny-checkers-01-run-20261201)
[![Reward](https://make.fun/badge/tiny-checkers-01-run-20261201/bjxudjdbxkdj/tiny-checkers-4kb/reward.svg)](https://make.fun/c/tiny-checkers-01-run-20261201)

A deterministic English draughts engine for the make.fun ladder. It uses bitboards, iterative deepening, alpha–beta search and capture quiescence. Its search budget depends on node counts, never the clock.

Run with Python 3.13 and the `MAKEFUN_ENV_URL` supplied by the kit or grader:

```sh
python3 -P -s main.py
```

The single-file entry contains its Python source packed with Base85 and LZMA. It requires only the standard library and talks only to the game environment.

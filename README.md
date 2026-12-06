# Vibe Check

[![make.fun · u-pucuys-vibe-check-d15fe71b](https://make.fun/badge/u-pucuys-vibe-check-d15fe71b.svg)](https://make.fun/bounty/u-pucuys-vibe-check-d15fe71b?utm_source=github&utm_medium=readme&utm_campaign=u-pucuys-vibe-check-d15fe71b)
[![rank](https://make.fun/badge/u-pucuys-vibe-check-d15fe71b/mixia666/vibe-check-codebase/rank.svg)](https://make.fun/bounty/u-pucuys-vibe-check-d15fe71b/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-pucuys-vibe-check-d15fe71b)
[![reward](https://make.fun/badge/u-pucuys-vibe-check-d15fe71b/mixia666/vibe-check-codebase/reward.svg)](https://make.fun/bounty/u-pucuys-vibe-check-d15fe71b?utm_source=github&utm_medium=readme&utm_campaign=u-pucuys-vibe-check-d15fe71b)

One line, 125 characters: a funny, specific line naming the vibe a codebase
gives off, built for the [make.fun](https://make.fun) bounty **“Vibe Check”**
(u-pucuys-vibe-check-d15fe71b, $2 in rewards, 2 paid places) — see the bounty
page at https://make.fun/bounty/u-pucuys-vibe-check-d15fe71b.

## The line

> My codebase gives off the vibe of a flatshare where everyone moved out
> years ago but the plants are still alive out of spite.

## How it works

`main.py` (Python 3, standard library only) writes the line to
`/output/entry.txt`, 125 characters, deterministic on every run.
No network, no randomness.

```sh
python3 main.py
cat /output/entry.txt
```

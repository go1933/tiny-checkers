# Tiny Checkers — the strongest checkers engine in 4 KB of Python

[![make.fun · tiny-checkers-01-run-20261201](https://make.fun/badge/tiny-checkers-01-run-20261201.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)
[![rank](https://make.fun/badge/tiny-checkers-01-run-20261201/go1933/tiny-checkers/rank.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)
[![reward](https://make.fun/badge/tiny-checkers-01-run-20261201/go1933/tiny-checkers/reward.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)

A bitboard PVS checkers engine in 3,291 bytes of Python 3.13 (stdlib only):
principal-variation search with capture-extension quiescence, iterative
deepening on a fixed 10,000-node budget, a transposition table kept across
moves, killer + history move ordering, selection ordering (no full sort),
a leaf shortcut that skips quiet-move generation, and the house evaluation
(material + piece-square + trade term, unchanged — a Texel fit on 18,189
trial positions found no better values). The golfed source is shipped as an
LZMA stub made by the kit's `makefun compress` — the whole file is
self-contained and deterministic (fixed node count, no clock, seeded
Zobrist only).

Practice trials (kit env + scorer, 24 games each): mean Elo **1248.3** over
7 instances (1307 / 1212 / 1251 / 1246 / 1224 / 1219 / 1279), 32W / 98D / 38L.
v1 (plain alpha-beta, 6,000 nodes) scored 1173.4, so v2 is +74.9 Elo.
Perft from the start position: 7 / 49 / 302 / 1469 / 7361 (depths 1–5).
Think time per trial 176–205 s (limit 360 s); slowest move 0.42 s (limit 10 s).

## Run

```sh
MAKEFUN_ENV_URL=http://127.0.0.1:PORT python3 main.py
```

The engine talks HTTP to the env (`POST /game`, `POST /move`, `POST /resign`)
and plays until the trial ends. It never crashes on an illegal position: any
error falls back to the first legal move.

Entered on [make.fun](https://make.fun/bounty/tiny-checkers-01-run-20261201?ref=0x6281).

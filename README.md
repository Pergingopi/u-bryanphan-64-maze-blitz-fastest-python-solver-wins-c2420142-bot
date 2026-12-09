# 64-Maze Blitz: Fastest Python Solver Wins

[![make.fun](https://make.fun/badge/u-bryanphan-64-maze-blitz-fastest-python-solver-wins-c2420142.svg)](https://make.fun/bounty/u-bryanphan-64-maze-blitz-fastest-python-solver-wins-c2420142)

An exact shortest-path solver in a single Python 3.13 program
(`main.py`, standard library only, no network). It answers every maze
with the provably fewest 4-directional steps from `S` to `E` — never a
heuristic — and it is built for speed, because the bounty ranks passing
entries by CPU time.

## Contract

The grader mounts one test file as `/input/<id>.in` (the only file in
`/input`) and reads the answers from `/output/<id>.out`. Standard input
is closed and standard output is not read.

Input: first line `T`, then per maze a line `R C`, then `R` lines of
exactly `C` characters (`.` open, `#` wall, `S` start, `E` exit).
Output: one line per maze, the minimum number of 4-directional steps,
or `-1` when `E` cannot be reached.

## Solver

Per maze the solver runs a breadth-first search from both ends at
once, level by level, alternating one level from `S` and one from `E`,
over a flat grid padded with walls so no bounds check is ever needed:

1. **Flat padded grid** — each row is joined between wall columns
   with a wall row above and below, so every neighbour index always
   exists and a step can never wrap around a row edge. The grid is
   then translated so a wall reads `0` and an open cell reads `1`.
2. **One integer list for the whole search state** — `0` is a wall,
   `1` is an unvisited open cell, and anything else is a signed depth
   offset by 2: positive counting out from `S`, negative counting out
   from `E`. A cell reached from the other side ends the search with
   the exact sum of the two depths.
3. **Stop on first touch** — the search ends the moment the two
   frontiers meet, so open grids cost about half a one-sided search,
   and a maze whose `S` or `E` is boxed into a small pocket dies as
   soon as that pocket is exhausted instead of flooding the open area.
4. **No per-cell overhead** — neighbours are unrolled (no offset
   loop), the hot loop is one list load and two comparisons per
   neighbour, and the input is parsed once with `bytes.split`. Locally
   the practice test (212,000 cells) solves in about 17 ms of solver
   CPU, far inside the 0.75-second cap per test.

## Local test

```sh
mkdir -p /tmp/maze-in /tmp/maze-out
cp <test>.in /tmp/maze-in/
MAKEFUN_INPUT_DIR=/tmp/maze-in MAKEFUN_OUTPUT_DIR=/tmp/maze-out python3 main.py
cat /tmp/maze-out/<test>.out
```

(The `MAKEFUN_INPUT_DIR` / `MAKEFUN_OUTPUT_DIR` overrides exist only
for local testing; the grader always mounts `/input` and `/output`.)

## License

MIT — see [LICENSE](LICENSE).

[![make.fun · u-hamsyh-minimum-spanning-tree-blitz-fastest-solver-0ebf78fa](https://make.fun/badge/u-hamsyh-minimum-spanning-tree-blitz-fastest-solver-0ebf78fa.svg)](https://make.fun/bounty/u-hamsyh-minimum-spanning-tree-blitz-fastest-solver-0ebf78fa?utm_source=github&utm_medium=readme&utm_campaign=u-hamsyh-minimum-spanning-tree-blitz-fastest-solver-0ebf78fa)
[![rank](https://make.fun/badge/u-hamsyh-minimum-spanning-tree-blitz-fastest-solver-0ebf78fa/Fawulana/u-hamsyh-minimum-spanning-tree-blitz-fastest-solver-0ebf78fa-entry/rank.svg)](https://make.fun/bounty/u-hamsyh-minimum-spanning-tree-blitz-fastest-solver-0ebf78fa/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-hamsyh-minimum-spanning-tree-blitz-fastest-solver-0ebf78fa)
[![reward](https://make.fun/badge/u-hamsyh-minimum-spanning-tree-blitz-fastest-solver-0ebf78fa/Fawulana/u-hamsyh-minimum-spanning-tree-blitz-fastest-solver-0ebf78fa-entry/reward.svg)](https://make.fun/bounty/u-hamsyh-minimum-spanning-tree-blitz-fastest-solver-0ebf78fa?utm_source=github&utm_medium=readme&utm_campaign=u-hamsyh-minimum-spanning-tree-blitz-fastest-solver-0ebf78fa)

# Minimum Spanning Tree Blitz — Fastest Exact Solver

Single-file Python 3.13 (stdlib only) Kruskal solver. Reads the graph from
`/input/<id>.in` (the only file in `/input`, found dynamically) and writes the
exact MST total weight, or `-1` if disconnected, to `/output/<id>.out`.

## Approach

1. **Parse (C speed):** read the whole file as bytes, `split()` + `map(int, …)`
   converts all integers without a Python-level loop.
2. **Sort (C speed):** slice the flat int list into `u` / `v` / `w` columns,
   then sort edge indices once by weight —
   `sorted(range(m), key=ws.__getitem__)`. Sorting indices with C-level key
   calls and int comparisons measured ~20% faster than sorting
   `(weight, u, v)` tuples on 100k-edge inputs.
3. **Union-find:** iterative find with path halving + union by size, in one
   tight loop over the sorted indices; stops as soon as `n − 1` edges are
   taken. Loops (`u == v`) are skipped before the finds.
4. **Exactness:** weights are Python ints throughout (up to `2⁶² − 1` each,
   totals past `2⁶³`); no floats anywhere. `n = 1` → `0`; fewer than `n − 1`
   taken edges → `-1` (covers isolated vertices and split components).

## Verification (local, Python 3.12.3; graders use 3.13)

- All 7 public examples pass, incl. the practice test (17,600 vertices /
  50,600 edges) in ~0.11 s wall, practice cap 1.5 s.
- 15 generated stress cases (dense, chain 49,800, star 39,600, equal
  weights 1–3, loops + repeated edges at 2⁵³–2⁵⁴, zeros + giants with an
  answer past 2⁶³, two disconnected shapes, max-size 50,000 / 100,000,
  tiny edge cases) all match an independent reference Kruskal.
- Max-size case: ~0.23 s wall including interpreter startup; hidden caps
  are 1.05–1.28 s.
- Two runs on the same input produce byte-identical output.

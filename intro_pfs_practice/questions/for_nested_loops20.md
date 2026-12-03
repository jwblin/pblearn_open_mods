---
id: intro_pfs_practice.for_nested_loops20
type: code
title: Counting warm readings in a seismic array grid
teaches: for_nested_loops
requires: for_loops_basic
---
A seismic array records station readings in `2` rows of `3` readings each: `[[14, 25, 22], [27, 12, 23]]`. Assign `grid` that list of lists and `warm_count` the value `0`. Using a `for` loop that iterates directly over each row in `grid`, with a nested `for` loop that iterates directly over each reading in that row, add `1` to `warm_count` whenever the reading is at least `15`. Print `warm_count`.

```starter
# your code here
```

```expected
4
```

```tests
assert grid == [[14, 25, 22], [27, 12, 23]]
assert warm_count == 4
```

```solution
grid = [[14, 25, 22], [27, 12, 23]]
warm_count = 0
for row in grid:
    for temp in row:
        if temp >= 15:
            warm_count += 1
print(warm_count)
```

```learn_more
For more information on nested `for` loops, see Section 7.2.5 in
Lin et al. (2022), *An Introduction to Python Programming for
Scientists and Engineers.*
```

---
id: intro_pfs_practice.for_nested_loops4
type: code
title: Counting warm readings in a seismic array grid
teaches: for_nested_loops
requires: for_loops_basic
---
A seismic array records station readings in `4` rows of `4` readings each: `[[27, 12, 13, 16], [20, 12, 13, 28], [24, 12, 27, 13], [18, 24, 30, 27]]`. Assign `grid` that list of lists and `warm_count` the value `0`. Using a `for` loop that iterates directly over each row in `grid`, with a nested `for` loop that iterates directly over each reading in that row, add `1` to `warm_count` whenever the reading is at least `16`. Print `warm_count`.

```starter
# your code here
```

```expected
10
```

```tests
assert grid == [[27, 12, 13, 16], [20, 12, 13, 28], [24, 12, 27, 13], [18, 24, 30, 27]]
assert warm_count == 10
```

```solution
grid = [[27, 12, 13, 16], [20, 12, 13, 28], [24, 12, 27, 13], [18, 24, 30, 27]]
warm_count = 0
for row in grid:
    for temp in row:
        if temp >= 16:
            warm_count += 1
print(warm_count)
```

```learn_more
For more information on nested `for` loops, see Section 7.2.5 in
Lin et al. (2022), *An Introduction to Python Programming for
Scientists and Engineers.*
```

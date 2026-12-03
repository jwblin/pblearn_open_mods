---
id: intro_pfs_practice.for_nested_loops35
type: code
title: Counting warm readings in a solar farm grid
teaches: for_nested_loops
requires: for_loops_basic
---
A solar farm records panel outputs in `3` rows of `2` readings each: `[[13, 27], [25, 24], [22, 23]]`. Assign `grid` that list of lists and `warm_count` the value `0`. Using a `for` loop that iterates directly over each row in `grid`, with a nested `for` loop that iterates directly over each reading in that row, add `1` to `warm_count` whenever the reading is at least `24`. Print `warm_count`.

```starter
# your code here
```

```expected
3
```

```tests
assert grid == [[13, 27], [25, 24], [22, 23]]
assert warm_count == 3
```

```solution
grid = [[13, 27], [25, 24], [22, 23]]
warm_count = 0
for row in grid:
    for temp in row:
        if temp >= 24:
            warm_count += 1
print(warm_count)
```

```learn_more
For more information on nested `for` loops, see Section 7.2.5 in
Lin et al. (2022), *An Introduction to Python Programming for
Scientists and Engineers.*
```

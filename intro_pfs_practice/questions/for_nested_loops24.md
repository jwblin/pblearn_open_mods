---
id: intro_pfs_practice.for_nested_loops24
type: code
title: Counting warm readings in a vineyard block grid
teaches: for_nested_loops
requires: for_loops_basic
---
A vineyard block records soil readings in `4` rows of `3` readings each: `[[30, 20, 20], [30, 23, 16], [26, 26, 21], [30, 16, 18]]`. Assign `grid` that list of lists and `warm_count` the value `0`. Using a `for` loop that iterates directly over each row in `grid`, with a nested `for` loop that iterates directly over each reading in that row, add `1` to `warm_count` whenever the reading is at least `20`. Print `warm_count`.

```starter
# your code here
```

```expected
9
```

```tests
assert grid == [[30, 20, 20], [30, 23, 16], [26, 26, 21], [30, 16, 18]]
assert warm_count == 9
```

```solution
grid = [[30, 20, 20], [30, 23, 16], [26, 26, 21], [30, 16, 18]]
warm_count = 0
for row in grid:
    for temp in row:
        if temp >= 20:
            warm_count += 1
print(warm_count)
```

```learn_more
For more information on nested `for` loops, see Section 7.2.5 in
Lin et al. (2022), *An Introduction to Python Programming for
Scientists and Engineers.*
```

---
id: intro_pfs_practice.for_nested_loops15
type: code
title: Counting warm readings in a mine ventilation grid grid
teaches: for_nested_loops
requires: for_loops_basic
---
A mine ventilation grid records gas readings in `4` rows of `3` readings each: `[[19, 24, 25], [27, 22, 16], [30, 23, 18], [19, 12, 26]]`. Assign `grid` that list of lists and `warm_count` the value `0`. Using a `for` loop that iterates directly over each row in `grid`, with a nested `for` loop that iterates directly over each reading in that row, add `1` to `warm_count` whenever the reading is at least `20`. Print `warm_count`.

```starter
# your code here
```

```expected
7
```

```tests
assert grid == [[19, 24, 25], [27, 22, 16], [30, 23, 18], [19, 12, 26]]
assert warm_count == 7
```

```solution
grid = [[19, 24, 25], [27, 22, 16], [30, 23, 18], [19, 12, 26]]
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

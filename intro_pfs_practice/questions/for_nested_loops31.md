---
id: intro_pfs_practice.for_nested_loops31
type: code
title: Counting warm readings in a mine ventilation grid grid
teaches: for_nested_loops
requires: for_loops_basic
---
A mine ventilation grid records gas readings in `3` rows of `4` readings each: `[[19, 20, 21, 12], [18, 14, 15, 20], [23, 10, 25, 28]]`. Assign `grid` that list of lists and `warm_count` the value `0`. Using a `for` loop that iterates directly over each row in `grid`, with a nested `for` loop that iterates directly over each reading in that row, add `1` to `warm_count` whenever the reading is at least `16`. Print `warm_count`.

```starter
# your code here
```

```expected
8
```

```tests
assert grid == [[19, 20, 21, 12], [18, 14, 15, 20], [23, 10, 25, 28]]
assert warm_count == 8
```

```solution
grid = [[19, 20, 21, 12], [18, 14, 15, 20], [23, 10, 25, 28]]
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

---
id: intro_pfs_practice.for_nested_loops23
type: code
title: Counting warm readings in a parking garage grid
teaches: for_nested_loops
requires: for_loops_basic
---
A parking garage records occupancy sensors in `4` rows of `4` readings each: `[[20, 20, 25, 17], [16, 25, 28, 23], [28, 22, 27, 16], [22, 13, 16, 29]]`. Assign `grid` that list of lists and `warm_count` the value `0`. Using a `for` loop that iterates directly over each row in `grid`, with a nested `for` loop that iterates directly over each reading in that row, add `1` to `warm_count` whenever the reading is at least `25`. Print `warm_count`.

```starter
# your code here
```

```expected
6
```

```tests
assert grid == [[20, 20, 25, 17], [16, 25, 28, 23], [28, 22, 27, 16], [22, 13, 16, 29]]
assert warm_count == 6
```

```solution
grid = [[20, 20, 25, 17], [16, 25, 28, 23], [28, 22, 27, 16], [22, 13, 16, 29]]
warm_count = 0
for row in grid:
    for temp in row:
        if temp >= 25:
            warm_count += 1
print(warm_count)
```

```learn_more
For more information on nested `for` loops, see Section 7.2.5 in
Lin et al. (2022), *An Introduction to Python Programming for
Scientists and Engineers.*
```

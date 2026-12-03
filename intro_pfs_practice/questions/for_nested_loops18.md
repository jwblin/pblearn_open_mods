---
id: intro_pfs_practice.for_nested_loops18
type: code
title: Counting warm readings in a server room grid
teaches: for_nested_loops
requires: for_loops_basic
---
A server room records rack temperatures in `4` rows of `4` readings each: `[[29, 28, 11, 26], [10, 28, 13, 30], [14, 18, 15, 30], [20, 11, 26, 29]]`. Assign `grid` that list of lists and `warm_count` the value `0`. Using a `for` loop that iterates directly over each row in `grid`, with a nested `for` loop that iterates directly over each reading in that row, add `1` to `warm_count` whenever the reading is at least `24`. Print `warm_count`.

```starter
# your code here
```

```expected
8
```

```tests
assert grid == [[29, 28, 11, 26], [10, 28, 13, 30], [14, 18, 15, 30], [20, 11, 26, 29]]
assert warm_count == 8
```

```solution
grid = [[29, 28, 11, 26], [10, 28, 13, 30], [14, 18, 15, 30], [20, 11, 26, 29]]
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

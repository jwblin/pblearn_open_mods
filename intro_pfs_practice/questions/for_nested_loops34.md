---
id: intro_pfs_practice.for_nested_loops34
type: code
title: Counting warm readings in a server room grid
teaches: for_nested_loops
requires: for_loops_basic
---
A server room records rack temperatures in `4` rows of `4` readings each: `[[15, 15, 27, 16], [18, 21, 19, 11], [27, 27, 12, 26], [16, 21, 30, 24]]`. Assign `grid` that list of lists and `warm_count` the value `0`. Using a `for` loop that iterates directly over each row in `grid`, with a nested `for` loop that iterates directly over each reading in that row, add `1` to `warm_count` whenever the reading is at least `25`. Print `warm_count`.

```starter
# your code here
```

```expected
5
```

```tests
assert grid == [[15, 15, 27, 16], [18, 21, 19, 11], [27, 27, 12, 26], [16, 21, 30, 24]]
assert warm_count == 5
```

```solution
grid = [[15, 15, 27, 16], [18, 21, 19, 11], [27, 27, 12, 26], [16, 21, 30, 24]]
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

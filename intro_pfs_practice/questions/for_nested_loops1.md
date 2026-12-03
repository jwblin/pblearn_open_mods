---
id: intro_pfs_practice.for_nested_loops1
type: code
title: Counting warm readings in a greenhouse grid
teaches: for_nested_loops
requires: for_loops_basic
---
A greenhouse records temperatures in `3` rows of `3` readings each: `[[16, 17, 16], [13, 19, 25], [27, 29, 17]]`. Assign `grid` that list of lists and `warm_count` the value `0`. Using a `for` loop that iterates directly over each row in `grid`, with a nested `for` loop that iterates directly over each reading in that row, add `1` to `warm_count` whenever the reading is at least `17`. Print `warm_count`.

```starter
# your code here
```

```expected
6
```

```tests
assert grid == [[16, 17, 16], [13, 19, 25], [27, 29, 17]]
assert warm_count == 6
```

```solution
grid = [[16, 17, 16], [13, 19, 25], [27, 29, 17]]
warm_count = 0
for row in grid:
    for temp in row:
        if temp >= 17:
            warm_count += 1
print(warm_count)
```

```learn_more
For more information on nested `for` loops, see Section 7.2.5 in
Lin et al. (2022), *An Introduction to Python Programming for
Scientists and Engineers.*
```

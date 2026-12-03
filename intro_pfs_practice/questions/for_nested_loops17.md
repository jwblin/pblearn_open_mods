---
id: intro_pfs_practice.for_nested_loops17
type: code
title: Counting warm readings in a greenhouse grid
teaches: for_nested_loops
requires: for_loops_basic
---
A greenhouse records temperatures in `4` rows of `3` readings each: `[[18, 22, 27], [19, 12, 18], [13, 14, 14], [21, 11, 16]]`. Assign `grid` that list of lists and `warm_count` the value `0`. Using a `for` loop that iterates directly over each row in `grid`, with a nested `for` loop that iterates directly over each reading in that row, add `1` to `warm_count` whenever the reading is at least `24`. Print `warm_count`.

```starter
# your code here
```

```expected
1
```

```tests
assert grid == [[18, 22, 27], [19, 12, 18], [13, 14, 14], [21, 11, 16]]
assert warm_count == 1
```

```solution
grid = [[18, 22, 27], [19, 12, 18], [13, 14, 14], [21, 11, 16]]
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

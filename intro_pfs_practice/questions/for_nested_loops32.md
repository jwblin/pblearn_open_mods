---
id: intro_pfs_practice.for_nested_loops32
type: code
title: Counting warm readings in a hydroponic rack grid
teaches: for_nested_loops
requires: for_loops_basic
---
A hydroponic rack records nutrient readings in `4` rows of `4` readings each: `[[23, 17, 16, 30], [28, 11, 25, 13], [29, 23, 10, 12], [10, 11, 21, 25]]`. Assign `grid` that list of lists and `warm_count` the value `0`. Using a `for` loop that iterates directly over each row in `grid`, with a nested `for` loop that iterates directly over each reading in that row, add `1` to `warm_count` whenever the reading is at least `22`. Print `warm_count`.

```starter
# your code here
```

```expected
7
```

```tests
assert grid == [[23, 17, 16, 30], [28, 11, 25, 13], [29, 23, 10, 12], [10, 11, 21, 25]]
assert warm_count == 7
```

```solution
grid = [[23, 17, 16, 30], [28, 11, 25, 13], [29, 23, 10, 12], [10, 11, 21, 25]]
warm_count = 0
for row in grid:
    for temp in row:
        if temp >= 22:
            warm_count += 1
print(warm_count)
```

```learn_more
For more information on nested `for` loops, see Section 7.2.5 in
Lin et al. (2022), *An Introduction to Python Programming for
Scientists and Engineers.*
```

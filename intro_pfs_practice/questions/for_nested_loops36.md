---
id: intro_pfs_practice.for_nested_loops36
type: mc
title: Predicting the output of a nested for loop summing a grid
teaches: for_nested_loops
requires: for_loops_basic
choices:
  - 10
  - 11
  - 9
  - Error
answer: a
---
Without running any code, what does the following program print?

```
grid = [[1, 2], [3, 4]]
total = 0
for row in grid:
    for x in row:
        total += x
print(total)
```

```learn_more
For more information on nested `for` loops, see Section 7.2.5 in
Lin et al. (2022), *An Introduction to Python Programming for
Scientists and Engineers.*
```

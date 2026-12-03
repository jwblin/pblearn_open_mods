---
id: intro_pfs_practice.for_nested_loops42
type: mc
title: Predicting the output of a 3-row nested for loop
teaches: for_nested_loops
requires: for_loops_basic
choices:
  - 12
  - 13
  - 11
  - Error
answer: a
---
Without running any code, what does the following program print?

```
grid = [[1, 1], [2, 2], [3, 3]]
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

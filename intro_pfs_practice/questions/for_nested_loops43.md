---
id: intro_pfs_practice.for_nested_loops43
type: mc
title: Predicting the output of a nested for loop that only counts the first column
teaches: for_nested_loops
requires: for_loops_basic
choices:
  - 60
  - 61
  - 59
  - Error
answer: a
---
Without running any code, what does the following program print?

```
grid = [[10, 1], [20, 2], [30, 3]]
total = 0
for row in grid:
    total += row[0]
print(total)
```

```learn_more
For more information on nested `for` loops, see Section 7.2.5 in
Lin et al. (2022), *An Introduction to Python Programming for
Scientists and Engineers.*
```

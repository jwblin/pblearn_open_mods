---
id: intro_pfs_practice.for_nested_loops39
type: mc
title: Predicting the output of a nested for loop with an inner-loop-only condition
teaches: for_nested_loops
requires: for_loops_basic
choices:
  - 2
  - 3
  - 1
  - Error
answer: a
---
Without running any code, what does the following program print?

```
grid = [[4, 9], [2, 7]]
big = 0
for row in grid:
    for x in row:
        if x > 5:
            big += 1
print(big)
```

```learn_more
For more information on nested `for` loops, see Section 7.2.5 in
Lin et al. (2022), *An Introduction to Python Programming for
Scientists and Engineers.*
```

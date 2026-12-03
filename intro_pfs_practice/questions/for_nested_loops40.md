---
id: intro_pfs_practice.for_nested_loops40
type: mc
title: Predicting the output of a nested for loop with a running product
teaches: for_nested_loops
requires: for_loops_basic
choices:
  - 6
  - 7
  - 5
  - Error
answer: a
---
Without running any code, what does the following program print?

```
grid = [[1, 2], [3, 1]]
product = 1
for row in grid:
    for x in row:
        product *= x
print(product)
```

```learn_more
For more information on nested `for` loops, see Section 7.2.5 in
Lin et al. (2022), *An Introduction to Python Programming for
Scientists and Engineers.*
```

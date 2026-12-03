---
id: intro_pfs_practice.for_nested_loops37
type: mc
title: Predicting the output of a nested for loop counting matches in a grid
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
grid = [[1, 5, 2], [8, 3, 5]]
count = 0
for row in grid:
    for x in row:
        if x == 5:
            count += 1
print(count)
```

```learn_more
For more information on nested `for` loops, see Section 7.2.5 in
Lin et al. (2022), *An Introduction to Python Programming for
Scientists and Engineers.*
```

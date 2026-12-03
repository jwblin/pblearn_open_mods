---
id: intro_pfs_practice.for_nested_loops41
type: mc
title: Predicting the output of a nested for loop counting rows that contain a negative value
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
grid = [[1, -2], [3, 4], [-5, 6]]
count = 0
for row in grid:
    has_neg = False
    for x in row:
        if x < 0:
            has_neg = True
    if has_neg:
        count += 1
print(count)
```

```learn_more
For more information on nested `for` loops, see Section 7.2.5 in
Lin et al. (2022), *An Introduction to Python Programming for
Scientists and Engineers.*
```

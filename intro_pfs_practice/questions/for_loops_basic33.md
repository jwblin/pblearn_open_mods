---
id: intro_pfs_practice.for_loops_basic33
type: mc
title: Predicting the output of a for loop counting negatives
teaches: for_loops_basic
requires: conditionals, lists
choices:
  - 3
  - 4
  - 2
  - Error
answer: a
---
Without running any code, what does the following program print?

```
count = 0
for x in [-3, 5, -1, 8, -9]:
    if x < 0:
        count += 1
print(count)
```

```learn_more
For more information on `for` loops, see Sections 6.2.3 and
6.2.5 in Lin et al. (2022), *An Introduction to Python Programming
for Scientists and Engineers.*
```

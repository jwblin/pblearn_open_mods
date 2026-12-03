---
id: intro_pfs_practice.general_nested_loops45
type: mc
title: Predicting the result of a while loop around a for loop with a condition
teaches: general_nested_loops
requires: for_loops_basic, while_loops_basic
choices:
  - 9
  - 10
  - 8
  - Error
answer: a
---
Without running any code, what does the following program print?

```
total = 0
cycle = 0
while cycle < 3:
    for j in range(5):
        if j % 2 == 0:
            total += 1
    cycle += 1
print(total)
```

```learn_more
For more information on general nested looping, see Sections
7.2.5 and 8.2.6 in Lin et al. (2022), *An Introduction to Python
Programming for Scientists and Engineers.*
```

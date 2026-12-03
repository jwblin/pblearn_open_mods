---
id: intro_pfs_practice.general_nested_loops40
type: mc
title: Predicting the result of a while loop around a for loop
teaches: general_nested_loops
requires: for_loops_basic, while_loops_basic
choices:
  - 4 8
  - 5 9
  - Error
  - None
answer: a
---
Without running any code, what does the following program print?

```
cycle = 0
total = 0
while cycle < 4:
    for j in range(2):
        total += 1
    cycle += 1
print(cycle, total)
```

```learn_more
For more information on general nested looping, see Sections
7.2.5 and 8.2.6 in Lin et al. (2022), *An Introduction to Python
Programming for Scientists and Engineers.*
```

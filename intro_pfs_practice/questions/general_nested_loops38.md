---
id: intro_pfs_practice.general_nested_loops38
type: mc
title: Predicting the result of a while loop around a while loop
teaches: general_nested_loops
requires: for_loops_basic, while_loops_basic
choices:
  - 12 12
  - 13 13
  - Error
  - None
answer: a
---
Without running any code, what does the following program print?

```
level = 0
count = 0
while level < 10:
    splash = 5
    while splash > 0:
        splash -= 2
        count += 1
    level += 3
print(level, count)
```

```learn_more
For more information on general nested looping, see Sections
7.2.5 and 8.2.6 in Lin et al. (2022), *An Introduction to Python
Programming for Scientists and Engineers.*
```

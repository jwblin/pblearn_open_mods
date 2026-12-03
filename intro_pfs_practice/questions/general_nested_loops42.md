---
id: intro_pfs_practice.general_nested_loops42
type: mc
title: Predicting the result of a while loop around a while loop that never runs
teaches: general_nested_loops
requires: for_loops_basic, while_loops_basic
choices:
  - 6 0
  - 7 1
  - Error
  - None
answer: a
---
Without running any code, what does the following program print?

```
level = 0
count = 0
while level < 6:
    inner = 10
    while inner < 5:
        inner += 1
        count += 1
    level += 2
print(level, count)
```

```learn_more
For more information on general nested looping, see Sections
7.2.5 and 8.2.6 in Lin et al. (2022), *An Introduction to Python
Programming for Scientists and Engineers.*
```

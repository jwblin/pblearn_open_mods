---
id: intro_pfs_practice.general_nested_loops46
type: mc
title: Predicting the result of a for loop around a while loop counting down
teaches: general_nested_loops
requires: for_loops_basic, while_loops_basic
choices:
  - 4
  - 5
  - 3
  - Error
answer: a
---
Without running any code, what does the following program print?

```
total = 0
for i in range(2):
    n = 6
    while n > 0:
        n -= 3
        total += 1
print(total)
```

```learn_more
For more information on general nested looping, see Sections
7.2.5 and 8.2.6 in Lin et al. (2022), *An Introduction to Python
Programming for Scientists and Engineers.*
```

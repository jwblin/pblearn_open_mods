---
id: intro_pfs_practice.general_nested_loops43
type: mc
title: Predicting the result of a for loop around a while loop that resets each pass
teaches: general_nested_loops
requires: for_loops_basic, while_loops_basic
choices:
  - 12
  - 13
  - 11
  - Error
answer: a
---
Without running any code, what does the following program print?

```
total = 0
for i in range(2):
    n = 0
    while n < 3:
        n += 1
        total += n
print(total)
```

```learn_more
For more information on general nested looping, see Sections
7.2.5 and 8.2.6 in Lin et al. (2022), *An Introduction to Python
Programming for Scientists and Engineers.*
```

---
id: intro_pfs_practice.general_nested_loops44
type: mc
title: Predicting the result of nested loops with an inner break
teaches: general_nested_loops
requires: for_loops_basic, while_loops_basic
choices:
  - 6
  - 7
  - 5
  - Error
answer: a
---
Without running any code, what does the following program print?

```
count = 0
for i in range(3):
    j = 0
    while j < 10:
        j += 1
        count += 1
        if j == 2:
            break
print(count)
```

```learn_more
For more information on general nested looping, see Sections
7.2.5 and 8.2.6 in Lin et al. (2022), *An Introduction to Python
Programming for Scientists and Engineers.*
```

---
id: intro_pfs_practice.general_nested_loops47
type: mc
title: Predicting the result of deeply nested loops with three levels
teaches: general_nested_loops
requires: for_loops_basic, while_loops_basic
choices:
  - 8
  - 9
  - 7
  - Error
answer: a
---
Without running any code, what does the following program print?

```
count = 0
for i in range(2):
    for j in range(2):
        k = 0
        while k < 2:
            k += 1
            count += 1
print(count)
```

```learn_more
For more information on general nested looping, see Sections
7.2.5 and 8.2.6 in Lin et al. (2022), *An Introduction to Python
Programming for Scientists and Engineers.*
```

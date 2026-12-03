---
id: intro_pfs_practice.for_loops_intermed39
type: mc
title: Predicting a for loop that breaks once a running total crosses a limit
teaches: for_loops_intermed
requires: for_loops_basic
choices:
  - 15
  - 16
  - 14
  - Error
answer: a
---
Without running any code, what does the following program print?

```
total = 0
for n in [4, 5, 6, 7, 8]:
    total += n
    if total >= 15:
        break
print(total)
```

```learn_more
For more information on `for` loops, see Sections 6.2.3 and
6.2.5 in Lin et al. (2022), *An Introduction to Python Programming
for Scientists and Engineers.*
```

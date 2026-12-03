---
id: intro_pfs_practice.for_loop_control41
type: mc
title: Predicting a for loop that breaks early based on a running total
teaches: for_loop_control
requires: for_loops_basic
choices:
  - 16
  - 17
  - 15
  - Error
answer: a
---
Without running any code, what does the following program print?

```
total = 0
for n in [3, 5, 8, 10, 12]:
    total += n
    if total >= 15:
        break
print(total)
```

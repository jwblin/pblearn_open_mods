---
id: intro_pfs_practice.for_loop_control39
type: mc
title: Predicting a for loop using continue to skip evens
teaches: for_loop_control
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
for n in range(2, 8):
    if n % 2 == 0:
        continue
    total += n
print(total)
```

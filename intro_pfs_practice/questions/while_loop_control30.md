---
id: intro_pfs_practice.while_loop_control30
type: mc
title: Predicting a while loop using continue to skip a single value
teaches: while_loop_control
requires: while_loops_basic
choices:
  - 13
  - 14
  - 12
  - Error
answer: a
---
Without running any code, what does the following program print?

```
n = 0
total = 0
while n < 5:
    n += 1
    if n == 2:
        continue
    total += n
print(total)
```

---
id: intro_pfs_practice.while_loop_control28
type: mc
title: Predicting a while loop that breaks early
teaches: while_loop_control
requires: while_loops_basic
choices:
  - 10
  - 11
  - 9
  - Error
answer: a
---
Without running any code, what does the following program print?

```
n = 0
total = 0
while n < 10:
    n += 1
    total += n
    if total >= 10:
        break
print(total)
```

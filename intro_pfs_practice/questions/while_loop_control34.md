---
id: intro_pfs_practice.while_loop_control34
type: mc
title: Predicting a while loop that never reaches its break condition
teaches: while_loop_control
requires: while_loops_basic
choices:
  - 6
  - 7
  - 5
  - Error
answer: a
---
Without running any code, what does the following program print?

```
n = 0
total = 0
while n < 3:
    n += 1
    total += n
    if total >= 100:
        break
print(total)
```

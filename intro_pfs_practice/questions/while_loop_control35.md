---
id: intro_pfs_practice.while_loop_control35
type: mc
title: Predicting a while loop with continue placed before an increment used later
teaches: while_loop_control
requires: while_loops_basic
choices:
  - 18
  - 19
  - 17
  - Error
answer: a
---
Without running any code, what does the following program print?

```
n = 0
total = 0
while n < 6:
    n += 1
    if n == 1 or n == 2:
        continue
    total += n
print(total)
```

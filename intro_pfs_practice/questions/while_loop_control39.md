---
id: intro_pfs_practice.while_loop_control39
type: mc
title: Predicting a while loop whose continue never actually triggers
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
while n < 4:
    n += 1
    if n > 100:
        continue
    total += n
print(total)
```

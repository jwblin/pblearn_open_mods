---
id: intro_pfs_practice.while_loop_control33
type: mc
title: Predicting a while loop combining continue and a running count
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
count = 0
while n < 8:
    n += 1
    if n % 3 == 0:
        continue
    count += 1
print(count)
```

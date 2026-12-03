---
id: intro_pfs_practice.while_loop_control31
type: mc
title: Predicting a while loop that breaks on the first match
teaches: while_loop_control
requires: while_loops_basic
choices:
  - 7
  - 8
  - 6
  - Error
answer: a
---
Without running any code, what does the following program print?

```
n = 0
found = -1
while n < 10:
    n += 1
    if n % 7 == 0:
        found = n
        break
print(found)
```

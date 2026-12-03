---
id: intro_pfs_practice.while_loop_control29
type: mc
title: Predicting a while loop using continue to skip evens
teaches: while_loop_control
requires: while_loops_basic
choices:
  - 9
  - 10
  - 8
  - Error
answer: a
---
Without running any code, what does the following program print?

```
n = 0
total = 0
while n < 6:
    n += 1
    if n % 2 == 0:
        continue
    total += n
print(total)
```

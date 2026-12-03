---
id: intro_pfs_practice.while_loop_control37
type: mc
title: Predicting a while loop combining continue with a separate skip counter
teaches: while_loop_control
requires: while_loops_basic
choices:
  - 16 3
  - 17 4
  - Error
  - None
answer: a
---
Without running any code, what does the following program print?

```
n = 0
total = 0
skipped = 0
while n < 7:
    n += 1
    if n % 2 == 0:
        skipped += 1
        continue
    total += n
print(total, skipped)
```

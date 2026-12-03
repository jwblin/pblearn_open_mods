---
id: intro_pfs_practice.while_loop_control40
type: mc
title: Predicting a while loop that counts skipped values
teaches: while_loop_control
requires: while_loops_basic
choices:
  - 3
  - 4
  - 2
  - Error
answer: a
---
Without running any code, what does the following program print?

```
n = 0
skipped = 0
while n < 9:
    n += 1
    if n % 3 != 0:
        continue
    skipped += 1
print(skipped)
```

---
id: intro_pfs_practice.for_loop_control42
type: mc
title: Predicting a for loop combining continue with a separate skip counter
teaches: for_loop_control
requires: for_loops_basic
choices:
  - 16 3
  - 17 4
  - Error
  - None
answer: a
---
Without running any code, what does the following program print?

```
total = 0
skipped = 0
for n in range(1, 8):
    if n % 2 == 0:
        skipped += 1
        continue
    total += n
print(total, skipped)
```

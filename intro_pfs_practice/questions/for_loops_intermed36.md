---
id: intro_pfs_practice.for_loops_intermed36
type: mc
title: Predicting a for loop that skips one value with continue
teaches: for_loops_intermed
requires: for_loops_basic
choices:
  - 12
  - 13
  - 11
  - Error
answer: a
---
Without running any code, what does the following program print?

```
total = 0
for n in range(1, 6):
    if n == 3:
        continue
    total += n
print(total)
```

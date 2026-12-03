---
id: intro_pfs_practice.for_loops_intermed34
type: mc
title: Predicting a for loop combining a running max with a count
teaches: for_loops_intermed
requires: for_loops_basic
choices:
  - 5 5
  - 6 6
  - 4 4
  - Error
answer: a
---
Without running any code, what does the following program print?

```
best = 0
count = 0
for n in range(1, 6):
    if n > best:
        best = n
        count += 1
print(best, count)
```

---
id: intro_pfs_practice.for_loops_intermed40
type: mc
title: Predicting a for loop that resets a streak counter
teaches: for_loops_intermed
requires: for_loops_basic
choices:
  - 1
  - 2
  - 0
  - Error
answer: a
---
Without running any code, what does the following program print?

```
streak = 0
best = 0
for n in range(1, 7):
    if n % 2 == 0:
        streak += 1
    else:
        streak = 0
    if streak > best:
        best = streak
print(best)
```

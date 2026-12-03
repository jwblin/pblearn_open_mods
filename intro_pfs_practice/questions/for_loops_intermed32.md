---
id: intro_pfs_practice.for_loops_intermed32
type: mc
title: Predicting a for loop with a nested if/elif/else
teaches: for_loops_intermed
requires: for_loops_basic
choices:
  - 9 5
  - 10 6
  - 8 4
  - Error
answer: a
---
Without running any code, what does the following program print?

```
big = 0
small = 0
for n in range(1, 6):
    if n > 3:
        big += n
    elif n > 1:
        small += n
print(big, small)
```

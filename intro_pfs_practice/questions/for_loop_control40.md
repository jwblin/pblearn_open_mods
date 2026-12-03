---
id: intro_pfs_practice.for_loop_control40
type: mc
title: Predicting a for loop that breaks on the first match
teaches: for_loop_control
requires: for_loops_basic
choices:
  - 7
  - 8
  - 6
  - Error
answer: a
---
Without running any code, what does the following program print?

```
found = -1
for n in range(1, 10):
    if n % 7 == 0:
        found = n
        break
print(found)
```

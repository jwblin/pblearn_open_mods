---
id: intro_pfs_practice.for_loop_control43
type: mc
title: Predicting a for loop whose continue never actually triggers
teaches: for_loop_control
requires: for_loops_basic
choices:
  - 10
  - 11
  - 9
  - Error
answer: a
---
Without running any code, what does the following program print?

```
total = 0
for n in range(1, 5):
    if n > 100:
        continue
    total += n
print(total)
```

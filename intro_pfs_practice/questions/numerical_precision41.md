---
id: intro_pfs_practice.numerical_precision41
type: mc
title: Predicting whether a 9-step accumulated total equals the exact sum
teaches: numerical_precision
requires: numeric_types, arithmetic, for_loops_basic
choices:
  - False
  - True
  - It depends on the machine
  - Error
answer: a
---
Without running any code, what does the following program print?

```
total = 0
for _ in range(9):
    total += 0.1
print(total == 0.9)
```

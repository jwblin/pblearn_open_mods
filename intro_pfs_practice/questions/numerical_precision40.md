---
id: intro_pfs_practice.numerical_precision40
type: mc
title: Predicting whether a 3-step accumulated total equals the exact sum
teaches: numerical_precision
requires: numeric_types, arithmetic, for_loops_basic
choices:
  - It depends on the machine
  - Error
  - True
  - False
answer: d
---
Without running any code, what does the following program print?

```
total = 0
for _ in range(3):
    total += 0.1
print(total == 0.3)
```

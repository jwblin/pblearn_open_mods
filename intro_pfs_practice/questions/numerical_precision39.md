---
id: intro_pfs_practice.numerical_precision39
type: mc
title: Predicting whether an accumulated flow-meter total equals the exact sum
teaches: numerical_precision
requires: numeric_types, arithmetic, for_loops_basic
choices:
  - True
  - False
  - Error
  - It depends on the machine
answer: b
---
Without running any code, what does the following program print?

```
total = 0
for _ in range(10):
    total += 0.1
print(total == 1.0)
```

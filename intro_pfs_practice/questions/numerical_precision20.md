---
id: intro_pfs_practice.numerical_precision20
type: code
title: Reporting a sound level to the nearest whole decibel
teaches: numerical_precision
requires: numeric_types, arithmetic
---
A sound-level meter reads `85.67` decibels, far more precisely than is meaningful to report. Assign `level` that value. Print it rounded to the nearest whole decibel.

```starter
# your code here
```

```expected
86.0
```

```solution
level = 85.67
print(round(level, 0))
```

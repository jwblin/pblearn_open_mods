---
id: intro_pfs_practice.numerical_precision18
type: code
title: Reporting a pH reading to a fixed number of decimal places
teaches: numerical_precision
requires: numeric_types, arithmetic
---
A water-quality sensor reads a pH of `7.123456`, far more precisely than is meaningful to report. Assign `ph` that value. Print it rounded to `2` decimal places.

```starter
# your code here
```

```expected
7.12
```

```solution
ph = 7.123456
print(round(ph, 2))
```

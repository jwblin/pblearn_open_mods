---
id: intro_pfs_practice.numerical_precision21
type: code
title: Reporting a salinity reading to a fixed number of decimal places
teaches: numerical_precision
requires: numeric_types, arithmetic
---
A CTD probe measures seawater salinity at `35.123456` psu, far more precisely than is meaningful to report. Assign `salinity` that value. Print it rounded to `3` decimal places.

```starter
# your code here
```

```expected
35.123
```

```solution
salinity = 35.123456
print(round(salinity, 3))
```

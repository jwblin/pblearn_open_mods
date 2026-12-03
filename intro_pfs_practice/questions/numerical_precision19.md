---
id: intro_pfs_practice.numerical_precision19
type: code
title: Reporting a stellar temperature to a fixed number of decimal places
teaches: numerical_precision
requires: numeric_types, arithmetic
---
A spectrograph measures a star's surface temperature at `5778.456` kelvin, far more precisely than is meaningful to report. Assign `temperature` that value. Print it rounded to `1` decimal place.

```starter
# your code here
```

```expected
5778.5
```

```solution
temperature = 5778.456
print(round(temperature, 1))
```

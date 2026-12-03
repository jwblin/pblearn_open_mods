---
id: intro_pfs_practice.numerical_precision24
type: code
title: Rounding a furnace temperature using a keyword argument
teaches: numerical_precision
requires: numeric_types, arithmetic, keyword_arguments
---
A furnace log records a temperature of `812.34` degrees, far more precisely than is meaningful to report. Assign `temperature` that value. Print it rounded to `1` decimal place, passing the number of decimal places as a keyword argument.

```starter
# your code here
```

```expected
812.3
```

```solution
temperature = 812.34
print(round(temperature, ndigits=1))
```

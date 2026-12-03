---
id: intro_pfs_practice.numerical_precision23
type: code
title: Rounding a seismic magnitude using a keyword argument
teaches: numerical_precision
requires: numeric_types, arithmetic, keyword_arguments
---
A seismograph computes a magnitude of `5.6789`, far more precisely than is meaningful to report. Assign `magnitude` that value. Print it rounded to `2` decimal places, passing the number of decimal places as a keyword argument.

```starter
# your code here
```

```expected
5.68
```

```solution
magnitude = 5.6789
print(round(magnitude, ndigits=2))
```

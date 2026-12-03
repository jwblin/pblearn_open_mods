---
id: intro_pfs_practice.numerical_precision22
type: code
title: Rounding a dose using a keyword argument
teaches: numerical_precision
requires: numeric_types, arithmetic, keyword_arguments
---
A pharmacy calculates a dose of `12.3456` mg, far more precisely than is meaningful to dispense. Assign `dose` that value. Print it rounded to `1` decimal place, passing the number of decimal places as a keyword argument.

```starter
# your code here
```

```expected
12.3
```

```solution
dose = 12.3456
print(round(dose, ndigits=1))
```

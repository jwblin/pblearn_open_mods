---
id: intro_pfs_practice.numerical_precision3
type: code
title: Comparing two wave-height totals safely instead of with ==
teaches: numerical_precision
requires: numeric_types, arithmetic
---
A lab wants to check whether two measured wave-height totals are close enough to call equal, rather than relying on exact equality, which floating-point roundoff can break. Assign `a` the value `0.3 + 0.3` and `b` the value `0.6`. Print whether `a` and `b` are within `1e-9` of each other, using the absolute value of their difference rather than the `==` operator.

```starter
# your code here
```

```expected
True
```

```solution
a = 0.3 + 0.3
b = 0.6
print(abs(a - b) < 1e-9)
```

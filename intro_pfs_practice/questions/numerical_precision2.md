---
id: intro_pfs_practice.numerical_precision2
type: code
title: Comparing two brightness readings safely instead of with ==
teaches: numerical_precision
requires: numeric_types, arithmetic
---
A lab wants to check whether two measured star-brightness readings are close enough to call equal, rather than relying on exact equality, which floating-point roundoff can break. Assign `a` the value `0.2 + 0.4` and `b` the value `0.6`. Print whether `a` and `b` are within `1e-9` of each other, using the absolute value of their difference rather than the `==` operator.

```starter
# your code here
```

```expected
True
```

```solution
a = 0.2 + 0.4
b = 0.6
print(abs(a - b) < 1e-9)
```

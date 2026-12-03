---
id: intro_pfs_practice.booleans23
type: code
title: Checking a solar panel's output against a minimum yield
teaches: booleans
requires: variables
---
A solar panel array outputs `4.8` kW, checked against a minimum
yield of `5.0` kW. Assign `output` the value `4.8` and
`min_yield` the value `5.0`. Using a comparison operator, assign
`underperforming` the boolean result of whether `output` is less
than `min_yield`, then print `underperforming`.

```starter
# your code here
```

```expected
True
```

```tests
assert output == 4.8
assert min_yield == 5.0
assert underperforming is True
```

```solution
output = 4.8
min_yield = 5.0
underperforming = output < min_yield
print(underperforming)
```

```learn_more
For more information on booleans, see Section 8.2.2 in Lin et al.
(2022), *An Introduction to Python Programming for Scientists and
Engineers.*
```

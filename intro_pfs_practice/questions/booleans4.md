---
id: intro_pfs_practice.booleans4
type: code
title: Checking a hatchery tank's oxygen level against a safe minimum
teaches: booleans
requires: variables
---
A hatchery tank's reading is `6.8`, checked against a value of `7.0`. Assign `oxygen` the value `6.8` and `safe_minimum` the value `7.0`. Using a comparison operator, assign `low_oxygen` the boolean result of whether `oxygen` is less than `safe_minimum`, then print `low_oxygen`.

```starter
# your code here
```

```expected
True
```

```tests
assert oxygen == 6.8
assert safe_minimum == 7.0
assert low_oxygen is True
```

```solution
oxygen = 6.8
safe_minimum = 7.0
low_oxygen = oxygen < safe_minimum
print(low_oxygen)
```

```learn_more
For more information on booleans, see Section 8.2.2 in Lin et al.
(2022), *An Introduction to Python Programming for Scientists and
Engineers.*
```

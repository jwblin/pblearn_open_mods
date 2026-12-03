---
id: intro_pfs_practice.booleans_operators4
type: code
title: Determining if a sensor is uncalibrated
teaches: booleans_operators
requires: booleans
---
A piece of equipment's status flag `is_calibrated` is `False`. Assign `is_calibrated` the value `False`, then assign `is_uncalibrated` the boolean result of inverting `is_calibrated`, then print `is_uncalibrated`.

```starter
# your code here
```

```expected
True
```

```tests
assert is_calibrated is False
assert is_uncalibrated is True
```

```solution
is_calibrated = False
is_uncalibrated = not is_calibrated
print(is_uncalibrated)
```

```learn_more
For more information on boolean operators, see Section 8.2.2 in
Lin et al. (2022), *An Introduction to Python Programming for
Scientists and Engineers.*
```

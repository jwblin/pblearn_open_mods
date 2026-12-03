---
id: intro_pfs_practice.booleans_operators9
type: code
title: Checking a motor's RPM is within its rated band
teaches: booleans_operators
requires: booleans
---
A reading of `1800.0` is checked against a safe band from `1500.0` to `2000.0`. Assign `rpm` the value `1800.0`. Using `and`, assign `in_range` the boolean result of whether `rpm` is at least `1500.0` *and* at most `2000.0`, then print `in_range`.

```starter
# your code here
```

```expected
True
```

```tests
assert rpm == 1800.0
assert in_range is True
```

```solution
rpm = 1800.0
in_range = rpm >= 1500.0 and rpm <= 2000.0
print(in_range)
```

```learn_more
For more information on boolean operators, see Section 8.2.2 in
Lin et al. (2022), *An Introduction to Python Programming for
Scientists and Engineers.*
```

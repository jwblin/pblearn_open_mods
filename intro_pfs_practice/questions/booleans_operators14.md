---
id: intro_pfs_practice.booleans_operators14
type: code
title: Flagging a turbine RPM that fell outside its rated band
teaches: booleans_operators
requires: booleans
---
A reading of `3200.0` is checked against a safe band from `2000.0` to `3000.0`. Assign `rpm` the value `3200.0`. Using `or`, assign `out_of_range` the boolean result of whether `rpm` is below `2000.0` *or* above `3000.0`, then print `out_of_range`.

```starter
# your code here
```

```expected
True
```

```tests
assert rpm == 3200.0
assert out_of_range is True
```

```solution
rpm = 3200.0
out_of_range = rpm < 2000.0 or rpm > 3000.0
print(out_of_range)
```

```learn_more
For more information on boolean operators, see Section 8.2.2 in
Lin et al. (2022), *An Introduction to Python Programming for
Scientists and Engineers.*
```

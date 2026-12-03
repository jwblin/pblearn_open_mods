---
id: intro_pfs_practice.conditionals_bool_ops37
type: code
title: Shutting down an over-limit wind turbine
teaches: conditionals_bool_ops
requires: booleans_operators, conditionals
---
A wind turbine's wind speed reads `122.5` km/h (the limit is `119.9`) and its rpm reads `119.7` RPM (the limit is `122.6`). Assign `wind_speed` the value `122.5` and `rpm` the value `119.7`. Using an `if` statement (no `else`), print `SHUTDOWN` if either `wind_speed` or `rpm` exceeds its own limit, combining the two comparisons with `or`.

```starter
# your code here
```

```expected
SHUTDOWN
```

```tests
assert wind_speed == 122.5
assert rpm == 119.7
```

```solution
wind_speed = 122.5
rpm = 119.7
if wind_speed > 119.9 or rpm > 122.6:
    print("SHUTDOWN")
```

```learn_more
For more information on branching statements, see Section 6.2.4,
and for more information on boolean expressions, see Section 8.2.2,
both in Lin et al. (2022), *An Introduction to Python Programming
for Scientists and Engineers.*
```

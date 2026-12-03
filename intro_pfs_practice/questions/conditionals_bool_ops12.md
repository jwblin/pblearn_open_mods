---
id: intro_pfs_practice.conditionals_bool_ops12
type: code
title: Flagging a wind turbine as fully idle
teaches: conditionals_bool_ops
requires: booleans_operators, conditionals
---
A wind turbine's wind speed reads `75.6` km/h (the idle floor is `86.6`) and its rpm reads `118.6` RPM (the idle floor is `136.2`). Assign `wind_speed` the value `75.6` and `rpm` the value `118.6`. Using an `if` statement (no `else`), print `IDLE` only if *both* `wind_speed` and `rpm` are below their own idle floors, combining the two comparisons with `and`.

```starter
# your code here
```

```expected
IDLE
```

```tests
assert wind_speed == 75.6
assert rpm == 118.6
```

```solution
wind_speed = 75.6
rpm = 118.6
if wind_speed < 86.6 and rpm < 136.2:
    print("IDLE")
```

```learn_more
For more information on branching statements, see Section 6.2.4,
and for more information on boolean expressions, see Section 8.2.2,
both in Lin et al. (2022), *An Introduction to Python Programming
for Scientists and Engineers.*
```

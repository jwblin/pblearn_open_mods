---
id: intro_pfs_practice.conditionals_bool_ops22
type: code
title: Confirming a weather station is fully within limits
teaches: conditionals_bool_ops
requires: booleans_operators, conditionals
---
A weather station's wind speed reads `61.0` km/h (the limit is `69.4`) and its pressure reads `69.5` hPa (the limit is `87.1`). Assign `wind_speed` the value `61.0` and `pressure` the value `69.5`. Using an `if` statement (no `else`), print `OK` only if *both* `wind_speed` and `pressure` are within their own limits, combining the two comparisons with `and`.

```starter
# your code here
```

```expected
OK
```

```tests
assert wind_speed == 61.0
assert pressure == 69.5
```

```solution
wind_speed = 61.0
pressure = 69.5
if wind_speed <= 69.4 and pressure <= 87.1:
    print("OK")
```

```learn_more
For more information on branching statements, see Section 6.2.4,
and for more information on boolean expressions, see Section 8.2.2,
both in Lin et al. (2022), *An Introduction to Python Programming
for Scientists and Engineers.*
```

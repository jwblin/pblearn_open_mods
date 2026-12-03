---
id: intro_pfs_practice.conditionals11
type: code
title: Raising an alarm on a wind turbine threshold
teaches: conditionals
requires: booleans
---
A wind turbine's wind speed reads `433.8` km/h. The safe limit is `412.6` km/h. Assign `wind_speed` the value `433.8`. Print `ALERT` only if `wind_speed` exceeds the safe limit.

```starter
# your code here
```

```expected
ALERT
```

```tests
assert wind_speed == 433.8
```

```solution
wind_speed = 433.8
if wind_speed > 412.6:
    print("ALERT")
```

```learn_more
For more information on branching statements, see Section 6.2.4 in
Lin et al. (2022), *An Introduction to Python Programming for
Scientists and Engineers.*
```

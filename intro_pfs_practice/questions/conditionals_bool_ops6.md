---
id: intro_pfs_practice.conditionals_bool_ops6
type: code
title: Confirming a satellite is fully within limits
teaches: conditionals_bool_ops
requires: booleans_operators, conditionals
---
A satellite's battery level reads `179.1` percent (the limit is `196.4`) and its temperature reads `50.5` degrees Celsius (the limit is `57.0`). Assign `battery_level` the value `179.1` and `temperature` the value `50.5`. Using an `if` statement (no `else`), print `OK` only if *both* `battery_level` and `temperature` are within their own limits, combining the two comparisons with `and`.

```starter
# your code here
```

```expected
OK
```

```tests
assert battery_level == 179.1
assert temperature == 50.5
```

```solution
battery_level = 179.1
temperature = 50.5
if battery_level <= 196.4 and temperature <= 57.0:
    print("OK")
```

```learn_more
For more information on branching statements, see Section 6.2.4,
and for more information on boolean expressions, see Section 8.2.2,
both in Lin et al. (2022), *An Introduction to Python Programming
for Scientists and Engineers.*
```

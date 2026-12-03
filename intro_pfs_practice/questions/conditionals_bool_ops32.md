---
id: intro_pfs_practice.conditionals_bool_ops32
type: code
title: Flagging a drone as fully idle
teaches: conditionals_bool_ops
requires: booleans_operators, conditionals
---
A drone's altitude reads `54.3` m (the idle floor is `59.3`) and its battery level reads `56.0` percent (the idle floor is `60.1`). Assign `altitude` the value `54.3` and `battery_level` the value `56.0`. Using an `if` statement (no `else`), print `IDLE` only if *both* `altitude` and `battery_level` are below their own idle floors, combining the two comparisons with `and`.

```starter
# your code here
```

```expected
IDLE
```

```tests
assert altitude == 54.3
assert battery_level == 56.0
```

```solution
altitude = 54.3
battery_level = 56.0
if altitude < 59.3 and battery_level < 60.1:
    print("IDLE")
```

```learn_more
For more information on branching statements, see Section 6.2.4,
and for more information on boolean expressions, see Section 8.2.2,
both in Lin et al. (2022), *An Introduction to Python Programming
for Scientists and Engineers.*
```

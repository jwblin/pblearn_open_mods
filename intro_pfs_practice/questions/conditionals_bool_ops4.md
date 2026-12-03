---
id: intro_pfs_practice.conditionals_bool_ops4
type: code
title: Flagging a pump as fully idle
teaches: conditionals_bool_ops
requires: booleans_operators, conditionals
---
A pump's flow rate reads `110.3` L/min (the idle floor is `113.7`) and its vibration reads `168.8` mm/s (the idle floor is `174.0`). Assign `flow_rate` the value `110.3` and `vibration` the value `168.8`. Using an `if` statement (no `else`), print `IDLE` only if *both* `flow_rate` and `vibration` are below their own idle floors, combining the two comparisons with `and`.

```starter
# your code here
```

```expected
IDLE
```

```tests
assert flow_rate == 110.3
assert vibration == 168.8
```

```solution
flow_rate = 110.3
vibration = 168.8
if flow_rate < 113.7 and vibration < 174.0:
    print("IDLE")
```

```learn_more
For more information on branching statements, see Section 6.2.4,
and for more information on boolean expressions, see Section 8.2.2,
both in Lin et al. (2022), *An Introduction to Python Programming
for Scientists and Engineers.*
```

---
id: intro_pfs_practice.conditionals_bool_ops29
type: code
title: Shutting down an over-limit pump
teaches: conditionals_bool_ops
requires: booleans_operators, conditionals
---
A pump's flow rate reads `141.1` L/min (the limit is `127.3`) and its vibration reads `140.6` mm/s (the limit is `142.6`). Assign `flow_rate` the value `141.1` and `vibration` the value `140.6`. Using an `if` statement (no `else`), print `SHUTDOWN` if either `flow_rate` or `vibration` exceeds its own limit, combining the two comparisons with `or`.

```starter
# your code here
```

```expected
SHUTDOWN
```

```tests
assert flow_rate == 141.1
assert vibration == 140.6
```

```solution
flow_rate = 141.1
vibration = 140.6
if flow_rate > 127.3 or vibration > 142.6:
    print("SHUTDOWN")
```

```learn_more
For more information on branching statements, see Section 6.2.4,
and for more information on boolean expressions, see Section 8.2.2,
both in Lin et al. (2022), *An Introduction to Python Programming
for Scientists and Engineers.*
```

---
id: intro_pfs_practice.conditionals_bool_ops40
type: code
title: Flagging a river gauge as fully idle
teaches: conditionals_bool_ops
requires: booleans_operators, conditionals
---
A river gauge's level reads `120.5` m (the idle floor is `131.5`) and its flow rate reads `34.5` m3/s (the idle floor is `54.1`). Assign `level` the value `120.5` and `flow_rate` the value `34.5`. Using an `if` statement (no `else`), print `IDLE` only if *both* `level` and `flow_rate` are below their own idle floors, combining the two comparisons with `and`.

```starter
# your code here
```

```expected
IDLE
```

```tests
assert level == 120.5
assert flow_rate == 34.5
```

```solution
level = 120.5
flow_rate = 34.5
if level < 131.5 and flow_rate < 54.1:
    print("IDLE")
```

```learn_more
For more information on branching statements, see Section 6.2.4,
and for more information on boolean expressions, see Section 8.2.2,
both in Lin et al. (2022), *An Introduction to Python Programming
for Scientists and Engineers.*
```

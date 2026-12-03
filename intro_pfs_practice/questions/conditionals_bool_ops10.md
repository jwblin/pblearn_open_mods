---
id: intro_pfs_practice.conditionals_bool_ops10
type: code
title: Confirming a pipeline is fully within limits
teaches: conditionals_bool_ops
requires: booleans_operators, conditionals
---
A pipeline's pressure reads `145.1` psi (the limit is `152.1`) and its flow rate reads `102.0` L/min (the limit is `114.1`). Assign `pressure` the value `145.1` and `flow_rate` the value `102.0`. Using an `if` statement (no `else`), print `OK` only if *both* `pressure` and `flow_rate` are within their own limits, combining the two comparisons with `and`.

```starter
# your code here
```

```expected
OK
```

```tests
assert pressure == 145.1
assert flow_rate == 102.0
```

```solution
pressure = 145.1
flow_rate = 102.0
if pressure <= 152.1 and flow_rate <= 114.1:
    print("OK")
```

```learn_more
For more information on branching statements, see Section 6.2.4,
and for more information on boolean expressions, see Section 8.2.2,
both in Lin et al. (2022), *An Introduction to Python Programming
for Scientists and Engineers.*
```

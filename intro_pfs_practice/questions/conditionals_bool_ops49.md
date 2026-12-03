---
id: intro_pfs_practice.conditionals_bool_ops49
type: code
title: Shutting down an over-limit drilling rig
teaches: conditionals_bool_ops
requires: booleans_operators, conditionals
---
A drilling rig's torque reads `92.4` N*m (the limit is `79.5`) and its temperature reads `62.6` degrees Celsius (the limit is `80.7`). Assign `torque` the value `92.4` and `temperature` the value `62.6`. Using an `if` statement (no `else`), print `SHUTDOWN` if either `torque` or `temperature` exceeds its own limit, combining the two comparisons with `or`.

```starter
# your code here
```

```expected
SHUTDOWN
```

```tests
assert torque == 92.4
assert temperature == 62.6
```

```solution
torque = 92.4
temperature = 62.6
if torque > 79.5 or temperature > 80.7:
    print("SHUTDOWN")
```

```learn_more
For more information on branching statements, see Section 6.2.4,
and for more information on boolean expressions, see Section 8.2.2,
both in Lin et al. (2022), *An Introduction to Python Programming
for Scientists and Engineers.*
```

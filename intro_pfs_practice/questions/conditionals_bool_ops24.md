---
id: intro_pfs_practice.conditionals_bool_ops24
type: code
title: Flagging a drilling rig as fully idle
teaches: conditionals_bool_ops
requires: booleans_operators, conditionals
---
A drilling rig's torque reads `166.6` N*m (the idle floor is `172.9`) and its temperature reads `170.7` degrees Celsius (the idle floor is `179.6`). Assign `torque` the value `166.6` and `temperature` the value `170.7`. Using an `if` statement (no `else`), print `IDLE` only if *both* `torque` and `temperature` are below their own idle floors, combining the two comparisons with `and`.

```starter
# your code here
```

```expected
IDLE
```

```tests
assert torque == 166.6
assert temperature == 170.7
```

```solution
torque = 166.6
temperature = 170.7
if torque < 172.9 and temperature < 179.6:
    print("IDLE")
```

```learn_more
For more information on branching statements, see Section 6.2.4,
and for more information on boolean expressions, see Section 8.2.2,
both in Lin et al. (2022), *An Introduction to Python Programming
for Scientists and Engineers.*
```

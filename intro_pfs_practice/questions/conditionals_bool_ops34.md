---
id: intro_pfs_practice.conditionals_bool_ops34
type: code
title: Confirming a aquifer is fully within limits
teaches: conditionals_bool_ops
requires: booleans_operators, conditionals
---
A aquifer's water table reads `63.7` m (the limit is `65.2`) and its drawdown reads `86.9` m (the limit is `104.5`). Assign `water_table` the value `63.7` and `drawdown` the value `86.9`. Using an `if` statement (no `else`), print `OK` only if *both* `water_table` and `drawdown` are within their own limits, combining the two comparisons with `and`.

```starter
# your code here
```

```expected
OK
```

```tests
assert water_table == 63.7
assert drawdown == 86.9
```

```solution
water_table = 63.7
drawdown = 86.9
if water_table <= 65.2 and drawdown <= 104.5:
    print("OK")
```

```learn_more
For more information on branching statements, see Section 6.2.4,
and for more information on boolean expressions, see Section 8.2.2,
both in Lin et al. (2022), *An Introduction to Python Programming
for Scientists and Engineers.*
```

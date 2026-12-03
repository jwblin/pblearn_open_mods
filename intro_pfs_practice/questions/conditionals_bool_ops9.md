---
id: intro_pfs_practice.conditionals_bool_ops9
type: code
title: Shutting down an over-limit aquifer
teaches: conditionals_bool_ops
requires: booleans_operators, conditionals
---
A aquifer's water table reads `134.3` m (the limit is `132.2`) and its drawdown reads `54.5` m (the limit is `59.4`). Assign `water_table` the value `134.3` and `drawdown` the value `54.5`. Using an `if` statement (no `else`), print `SHUTDOWN` if either `water_table` or `drawdown` exceeds its own limit, combining the two comparisons with `or`.

```starter
# your code here
```

```expected
SHUTDOWN
```

```tests
assert water_table == 134.3
assert drawdown == 54.5
```

```solution
water_table = 134.3
drawdown = 54.5
if water_table > 132.2 or drawdown > 59.4:
    print("SHUTDOWN")
```

```learn_more
For more information on branching statements, see Section 6.2.4,
and for more information on boolean expressions, see Section 8.2.2,
both in Lin et al. (2022), *An Introduction to Python Programming
for Scientists and Engineers.*
```

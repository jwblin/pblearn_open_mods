---
id: intro_pfs_practice.conditionals_bool_ops13
type: code
title: Shutting down an over-limit coral reef
teaches: conditionals_bool_ops
requires: booleans_operators, conditionals
---
A coral reef's water temp reads `179.0` degrees Celsius (the limit is `159.4`) and its ph reads `90.0` pH (the limit is `93.2`). Assign `water_temp` the value `179.0` and `ph` the value `90.0`. Using an `if` statement (no `else`), print `SHUTDOWN` if either `water_temp` or `ph` exceeds its own limit, combining the two comparisons with `or`.

```starter
# your code here
```

```expected
SHUTDOWN
```

```tests
assert water_temp == 179.0
assert ph == 90.0
```

```solution
water_temp = 179.0
ph = 90.0
if water_temp > 159.4 or ph > 93.2:
    print("SHUTDOWN")
```

```learn_more
For more information on branching statements, see Section 6.2.4,
and for more information on boolean expressions, see Section 8.2.2,
both in Lin et al. (2022), *An Introduction to Python Programming
for Scientists and Engineers.*
```

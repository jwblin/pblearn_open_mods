---
id: intro_pfs_practice.conditionals_bool_ops38
type: code
title: Confirming a coral reef is fully within limits
teaches: conditionals_bool_ops
requires: booleans_operators, conditionals
---
A coral reef's water temp reads `84.7` degrees Celsius (the limit is `101.4`) and its ph reads `85.6` pH (the limit is `89.7`). Assign `water_temp` the value `84.7` and `ph` the value `85.6`. Using an `if` statement (no `else`), print `OK` only if *both* `water_temp` and `ph` are within their own limits, combining the two comparisons with `and`.

```starter
# your code here
```

```expected
OK
```

```tests
assert water_temp == 84.7
assert ph == 85.6
```

```solution
water_temp = 84.7
ph = 85.6
if water_temp <= 101.4 and ph <= 89.7:
    print("OK")
```

```learn_more
For more information on branching statements, see Section 6.2.4,
and for more information on boolean expressions, see Section 8.2.2,
both in Lin et al. (2022), *An Introduction to Python Programming
for Scientists and Engineers.*
```

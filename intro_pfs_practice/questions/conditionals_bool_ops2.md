---
id: intro_pfs_practice.conditionals_bool_ops2
type: code
title: Confirming a reactor is fully within limits
teaches: conditionals_bool_ops
requires: booleans_operators, conditionals
---
A reactor's pressure reads `128.3` kPa (the limit is `130.4`) and its temperature reads `94.3` degrees Celsius (the limit is `104.9`). Assign `pressure` the value `128.3` and `temperature` the value `94.3`. Using an `if` statement (no `else`), print `OK` only if *both* `pressure` and `temperature` are within their own limits, combining the two comparisons with `and`.

```starter
# your code here
```

```expected
OK
```

```tests
assert pressure == 128.3
assert temperature == 94.3
```

```solution
pressure = 128.3
temperature = 94.3
if pressure <= 130.4 and temperature <= 104.9:
    print("OK")
```

```learn_more
For more information on branching statements, see Section 6.2.4,
and for more information on boolean expressions, see Section 8.2.2,
both in Lin et al. (2022), *An Introduction to Python Programming
for Scientists and Engineers.*
```

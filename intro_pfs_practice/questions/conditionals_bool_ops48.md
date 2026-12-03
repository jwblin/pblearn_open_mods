---
id: intro_pfs_practice.conditionals_bool_ops48
type: code
title: Flagging a glacier survey as fully idle
teaches: conditionals_bool_ops
requires: booleans_operators, conditionals
---
A glacier survey's melt rate reads `188.1` mm/day (the idle floor is `193.3`) and its temperature reads `99.4` degrees Celsius (the idle floor is `104.7`). Assign `melt_rate` the value `188.1` and `temperature` the value `99.4`. Using an `if` statement (no `else`), print `IDLE` only if *both* `melt_rate` and `temperature` are below their own idle floors, combining the two comparisons with `and`.

```starter
# your code here
```

```expected
IDLE
```

```tests
assert melt_rate == 188.1
assert temperature == 99.4
```

```solution
melt_rate = 188.1
temperature = 99.4
if melt_rate < 193.3 and temperature < 104.7:
    print("IDLE")
```

```learn_more
For more information on branching statements, see Section 6.2.4,
and for more information on boolean expressions, see Section 8.2.2,
both in Lin et al. (2022), *An Introduction to Python Programming
for Scientists and Engineers.*
```

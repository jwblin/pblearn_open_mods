---
id: intro_pfs_practice.conditionals_bool_ops41
type: code
title: Shutting down an over-limit incubator
teaches: conditionals_bool_ops
requires: booleans_operators, conditionals
---
A incubator's temperature reads `185.5` degrees Celsius (the limit is `179.5`) and its humidity reads `146.4` percent (the limit is `154.4`). Assign `temperature` the value `185.5` and `humidity` the value `146.4`. Using an `if` statement (no `else`), print `SHUTDOWN` if either `temperature` or `humidity` exceeds its own limit, combining the two comparisons with `or`.

```starter
# your code here
```

```expected
SHUTDOWN
```

```tests
assert temperature == 185.5
assert humidity == 146.4
```

```solution
temperature = 185.5
humidity = 146.4
if temperature > 179.5 or humidity > 154.4:
    print("SHUTDOWN")
```

```learn_more
For more information on branching statements, see Section 6.2.4,
and for more information on boolean expressions, see Section 8.2.2,
both in Lin et al. (2022), *An Introduction to Python Programming
for Scientists and Engineers.*
```

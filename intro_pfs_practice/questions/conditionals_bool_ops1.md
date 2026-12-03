---
id: intro_pfs_practice.conditionals_bool_ops1
type: code
title: Shutting down an over-limit compressor
teaches: conditionals_bool_ops
requires: booleans_operators, conditionals
---
A compressor's pressure reads `112.0` psi (the limit is `98.6`) and its temperature reads `70.2` degrees Celsius (the limit is `72.6`). Assign `pressure` the value `112.0` and `temperature` the value `70.2`. Using an `if` statement (no `else`), print `SHUTDOWN` if either `pressure` or `temperature` exceeds its own limit, combining the two comparisons with `or`.

```starter
# your code here
```

```expected
SHUTDOWN
```

```tests
assert pressure == 112.0
assert temperature == 70.2
```

```solution
pressure = 112.0
temperature = 70.2
if pressure > 98.6 or temperature > 72.6:
    print("SHUTDOWN")
```

```learn_more
For more information on branching statements, see Section 6.2.4,
and for more information on boolean expressions, see Section 8.2.2,
both in Lin et al. (2022), *An Introduction to Python Programming
for Scientists and Engineers.*
```

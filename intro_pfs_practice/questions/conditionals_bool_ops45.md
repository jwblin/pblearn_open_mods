---
id: intro_pfs_practice.conditionals_bool_ops45
type: code
title: Shutting down an over-limit wastewater plant
teaches: conditionals_bool_ops
requires: booleans_operators, conditionals
---
A wastewater plant's ph reads `91.8` pH (the limit is `84.0`) and its turbidity reads `126.0` NTU (the limit is `127.6`). Assign `ph` the value `91.8` and `turbidity` the value `126.0`. Using an `if` statement (no `else`), print `SHUTDOWN` if either `ph` or `turbidity` exceeds its own limit, combining the two comparisons with `or`.

```starter
# your code here
```

```expected
SHUTDOWN
```

```tests
assert ph == 91.8
assert turbidity == 126.0
```

```solution
ph = 91.8
turbidity = 126.0
if ph > 84.0 or turbidity > 127.6:
    print("SHUTDOWN")
```

```learn_more
For more information on branching statements, see Section 6.2.4,
and for more information on boolean expressions, see Section 8.2.2,
both in Lin et al. (2022), *An Introduction to Python Programming
for Scientists and Engineers.*
```

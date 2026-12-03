---
id: intro_pfs_practice.conditionals_bool_ops25
type: code
title: Shutting down an over-limit power substation
teaches: conditionals_bool_ops
requires: booleans_operators, conditionals
---
A power substation's load reads `123.0` MW (the limit is `103.8`) and its temperature reads `178.7` degrees Celsius (the limit is `182.6`). Assign `load` the value `123.0` and `temperature` the value `178.7`. Using an `if` statement (no `else`), print `SHUTDOWN` if either `load` or `temperature` exceeds its own limit, combining the two comparisons with `or`.

```starter
# your code here
```

```expected
SHUTDOWN
```

```tests
assert load == 123.0
assert temperature == 178.7
```

```solution
load = 123.0
temperature = 178.7
if load > 103.8 or temperature > 182.6:
    print("SHUTDOWN")
```

```learn_more
For more information on branching statements, see Section 6.2.4,
and for more information on boolean expressions, see Section 8.2.2,
both in Lin et al. (2022), *An Introduction to Python Programming
for Scientists and Engineers.*
```

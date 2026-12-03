---
id: intro_pfs_practice.conditionals_bool_ops33
type: code
title: Shutting down an over-limit greenhouse
teaches: conditionals_bool_ops
requires: booleans_operators, conditionals
---
A greenhouse's humidity reads `102.0` percent (the limit is `101.0`) and its temperature reads `54.0` degrees Celsius (the limit is `57.9`). Assign `humidity` the value `102.0` and `temperature` the value `54.0`. Using an `if` statement (no `else`), print `SHUTDOWN` if either `humidity` or `temperature` exceeds its own limit, combining the two comparisons with `or`.

```starter
# your code here
```

```expected
SHUTDOWN
```

```tests
assert humidity == 102.0
assert temperature == 54.0
```

```solution
humidity = 102.0
temperature = 54.0
if humidity > 101.0 or temperature > 57.9:
    print("SHUTDOWN")
```

```learn_more
For more information on branching statements, see Section 6.2.4,
and for more information on boolean expressions, see Section 8.2.2,
both in Lin et al. (2022), *An Introduction to Python Programming
for Scientists and Engineers.*
```

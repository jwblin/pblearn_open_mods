---
id: intro_pfs_practice.conditionals_bool_ops17
type: code
title: Shutting down an over-limit cold storage
teaches: conditionals_bool_ops
requires: booleans_operators, conditionals
---
A cold storage's temperature reads `154.0` degrees Celsius (the limit is `137.0`) and its humidity reads `99.5` percent (the limit is `118.4`). Assign `temperature` the value `154.0` and `humidity` the value `99.5`. Using an `if` statement (no `else`), print `SHUTDOWN` if either `temperature` or `humidity` exceeds its own limit, combining the two comparisons with `or`.

```starter
# your code here
```

```expected
SHUTDOWN
```

```tests
assert temperature == 154.0
assert humidity == 99.5
```

```solution
temperature = 154.0
humidity = 99.5
if temperature > 137.0 or humidity > 118.4:
    print("SHUTDOWN")
```

```learn_more
For more information on branching statements, see Section 6.2.4,
and for more information on boolean expressions, see Section 8.2.2,
both in Lin et al. (2022), *An Introduction to Python Programming
for Scientists and Engineers.*
```

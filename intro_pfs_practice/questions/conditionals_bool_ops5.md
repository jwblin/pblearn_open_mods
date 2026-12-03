---
id: intro_pfs_practice.conditionals_bool_ops5
type: code
title: Shutting down an over-limit turbine
teaches: conditionals_bool_ops
requires: booleans_operators, conditionals
---
A turbine's rpm reads `156.1` RPM (the limit is `144.1`) and its vibration reads `183.7` mm/s (the limit is `192.2`). Assign `rpm` the value `156.1` and `vibration` the value `183.7`. Using an `if` statement (no `else`), print `SHUTDOWN` if either `rpm` or `vibration` exceeds its own limit, combining the two comparisons with `or`.

```starter
# your code here
```

```expected
SHUTDOWN
```

```tests
assert rpm == 156.1
assert vibration == 183.7
```

```solution
rpm = 156.1
vibration = 183.7
if rpm > 144.1 or vibration > 192.2:
    print("SHUTDOWN")
```

```learn_more
For more information on branching statements, see Section 6.2.4,
and for more information on boolean expressions, see Section 8.2.2,
both in Lin et al. (2022), *An Introduction to Python Programming
for Scientists and Engineers.*
```

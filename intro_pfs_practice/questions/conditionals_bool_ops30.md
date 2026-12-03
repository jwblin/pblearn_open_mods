---
id: intro_pfs_practice.conditionals_bool_ops30
type: code
title: Confirming a turbine is fully within limits
teaches: conditionals_bool_ops
requires: booleans_operators, conditionals
---
A turbine's rpm reads `167.3` RPM (the limit is `184.9`) and its vibration reads `150.8` mm/s (the limit is `167.0`). Assign `rpm` the value `167.3` and `vibration` the value `150.8`. Using an `if` statement (no `else`), print `OK` only if *both* `rpm` and `vibration` are within their own limits, combining the two comparisons with `and`.

```starter
# your code here
```

```expected
OK
```

```tests
assert rpm == 167.3
assert vibration == 150.8
```

```solution
rpm = 167.3
vibration = 150.8
if rpm <= 184.9 and vibration <= 167.0:
    print("OK")
```

```learn_more
For more information on branching statements, see Section 6.2.4,
and for more information on boolean expressions, see Section 8.2.2,
both in Lin et al. (2022), *An Introduction to Python Programming
for Scientists and Engineers.*
```

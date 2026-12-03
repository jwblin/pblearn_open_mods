---
id: intro_pfs_practice.conditionals_bool_ops14
type: code
title: Confirming a seismic station is fully within limits
teaches: conditionals_bool_ops
requires: booleans_operators, conditionals
---
A seismic station's amplitude reads `108.8` mm (the limit is `112.7`) and its frequency reads `153.3` Hz (the limit is `163.6`). Assign `amplitude` the value `108.8` and `frequency` the value `153.3`. Using an `if` statement (no `else`), print `OK` only if *both* `amplitude` and `frequency` are within their own limits, combining the two comparisons with `and`.

```starter
# your code here
```

```expected
OK
```

```tests
assert amplitude == 108.8
assert frequency == 153.3
```

```solution
amplitude = 108.8
frequency = 153.3
if amplitude <= 112.7 and frequency <= 163.6:
    print("OK")
```

```learn_more
For more information on branching statements, see Section 6.2.4,
and for more information on boolean expressions, see Section 8.2.2,
both in Lin et al. (2022), *An Introduction to Python Programming
for Scientists and Engineers.*
```

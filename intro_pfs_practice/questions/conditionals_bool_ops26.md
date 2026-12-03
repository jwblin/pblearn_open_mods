---
id: intro_pfs_practice.conditionals_bool_ops26
type: code
title: Confirming a compressor is fully within limits
teaches: conditionals_bool_ops
requires: booleans_operators, conditionals
---
A compressor's pressure reads `71.0` psi (the limit is `76.4`) and its temperature reads `74.6` degrees Celsius (the limit is `84.8`). Assign `pressure` the value `71.0` and `temperature` the value `74.6`. Using an `if` statement (no `else`), print `OK` only if *both* `pressure` and `temperature` are within their own limits, combining the two comparisons with `and`.

```starter
# your code here
```

```expected
OK
```

```tests
assert pressure == 71.0
assert temperature == 74.6
```

```solution
pressure = 71.0
temperature = 74.6
if pressure <= 76.4 and temperature <= 84.8:
    print("OK")
```

```learn_more
For more information on branching statements, see Section 6.2.4,
and for more information on boolean expressions, see Section 8.2.2,
both in Lin et al. (2022), *An Introduction to Python Programming
for Scientists and Engineers.*
```

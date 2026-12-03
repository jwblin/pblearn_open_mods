---
id: intro_pfs_practice.conditionals_bool_ops21
type: code
title: Shutting down an over-limit antenna array
teaches: conditionals_bool_ops
requires: booleans_operators, conditionals
---
A antenna array's signal reads `77.3` dB (the limit is `75.2`) and its temperature reads `52.0` degrees Celsius (the limit is `67.6`). Assign `signal` the value `77.3` and `temperature` the value `52.0`. Using an `if` statement (no `else`), print `SHUTDOWN` if either `signal` or `temperature` exceeds its own limit, combining the two comparisons with `or`.

```starter
# your code here
```

```expected
SHUTDOWN
```

```tests
assert signal == 77.3
assert temperature == 52.0
```

```solution
signal = 77.3
temperature = 52.0
if signal > 75.2 or temperature > 67.6:
    print("SHUTDOWN")
```

```learn_more
For more information on branching statements, see Section 6.2.4,
and for more information on boolean expressions, see Section 8.2.2,
both in Lin et al. (2022), *An Introduction to Python Programming
for Scientists and Engineers.*
```

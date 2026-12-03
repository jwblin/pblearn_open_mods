---
id: intro_pfs_practice.conditionals_bool_ops46
type: code
title: Confirming a antenna array is fully within limits
teaches: conditionals_bool_ops
requires: booleans_operators, conditionals
---
A antenna array's signal reads `48.3` dB (the limit is `54.2`) and its temperature reads `77.7` degrees Celsius (the limit is `91.9`). Assign `signal` the value `48.3` and `temperature` the value `77.7`. Using an `if` statement (no `else`), print `OK` only if *both* `signal` and `temperature` are within their own limits, combining the two comparisons with `and`.

```starter
# your code here
```

```expected
OK
```

```tests
assert signal == 48.3
assert temperature == 77.7
```

```solution
signal = 48.3
temperature = 77.7
if signal <= 54.2 and temperature <= 91.9:
    print("OK")
```

```learn_more
For more information on branching statements, see Section 6.2.4,
and for more information on boolean expressions, see Section 8.2.2,
both in Lin et al. (2022), *An Introduction to Python Programming
for Scientists and Engineers.*
```

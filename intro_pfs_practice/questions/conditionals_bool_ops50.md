---
id: intro_pfs_practice.conditionals_bool_ops50
type: code
title: Confirming a power substation is fully within limits
teaches: conditionals_bool_ops
requires: booleans_operators, conditionals
---
A power substation's load reads `162.7` MW (the limit is `176.1`) and its temperature reads `105.7` degrees Celsius (the limit is `121.9`). Assign `load` the value `162.7` and `temperature` the value `105.7`. Using an `if` statement (no `else`), print `OK` only if *both* `load` and `temperature` are within their own limits, combining the two comparisons with `and`.

```starter
# your code here
```

```expected
OK
```

```tests
assert load == 162.7
assert temperature == 105.7
```

```solution
load = 162.7
temperature = 105.7
if load <= 176.1 and temperature <= 121.9:
    print("OK")
```

```learn_more
For more information on branching statements, see Section 6.2.4,
and for more information on boolean expressions, see Section 8.2.2,
both in Lin et al. (2022), *An Introduction to Python Programming
for Scientists and Engineers.*
```

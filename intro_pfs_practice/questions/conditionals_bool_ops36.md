---
id: intro_pfs_practice.conditionals_bool_ops36
type: code
title: Flagging a solar array as fully idle
teaches: conditionals_bool_ops
requires: booleans_operators, conditionals
---
A solar array's output reads `87.5` kW (the idle floor is `104.6`) and its temperature reads `48.5` degrees Celsius (the idle floor is `68.4`). Assign `output` the value `87.5` and `temperature` the value `48.5`. Using an `if` statement (no `else`), print `IDLE` only if *both* `output` and `temperature` are below their own idle floors, combining the two comparisons with `and`.

```starter
# your code here
```

```expected
IDLE
```

```tests
assert output == 87.5
assert temperature == 48.5
```

```solution
output = 87.5
temperature = 48.5
if output < 104.6 and temperature < 68.4:
    print("IDLE")
```

```learn_more
For more information on branching statements, see Section 6.2.4,
and for more information on boolean expressions, see Section 8.2.2,
both in Lin et al. (2022), *An Introduction to Python Programming
for Scientists and Engineers.*
```

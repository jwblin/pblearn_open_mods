---
id: intro_pfs_practice.conditionals_bool_ops44
type: code
title: Flagging a vineyard as fully idle
teaches: conditionals_bool_ops
requires: booleans_operators, conditionals
---
A vineyard's soil moisture reads `161.4` percent (the idle floor is `177.9`) and its temperature reads `155.8` degrees Celsius (the idle floor is `170.9`). Assign `soil_moisture` the value `161.4` and `temperature` the value `155.8`. Using an `if` statement (no `else`), print `IDLE` only if *both* `soil_moisture` and `temperature` are below their own idle floors, combining the two comparisons with `and`.

```starter
# your code here
```

```expected
IDLE
```

```tests
assert soil_moisture == 161.4
assert temperature == 155.8
```

```solution
soil_moisture = 161.4
temperature = 155.8
if soil_moisture < 177.9 and temperature < 170.9:
    print("IDLE")
```

```learn_more
For more information on branching statements, see Section 6.2.4,
and for more information on boolean expressions, see Section 8.2.2,
both in Lin et al. (2022), *An Introduction to Python Programming
for Scientists and Engineers.*
```

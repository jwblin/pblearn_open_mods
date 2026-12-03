---
id: intro_pfs_practice.conditionals_bool_ops19
type: code
title: Printing a status for a vineyard with an if/else
teaches: conditionals_bool_ops
requires: booleans_operators, conditionals
---
A vineyard's soil moisture reads `130.5` percent (the limit is `147.1`) and its temperature reads `205.4` degrees Celsius (the limit is `199.0`). Assign `soil_moisture` the value `130.5` and `temperature` the value `205.4`. Using `if`/`else`, print `ALERT` if either exceeds its own limit (combine with `or`); otherwise print `OK`.

```starter
# your code here
```

```expected
ALERT
```

```tests
assert soil_moisture == 130.5
assert temperature == 205.4
```

```solution
soil_moisture = 130.5
temperature = 205.4
if soil_moisture > 147.1 or temperature > 199.0:
    print("ALERT")
else:
    print("OK")
```

```learn_more
For more information on branching statements, see Section 6.2.4,
and for more information on boolean expressions, see Section 8.2.2,
both in Lin et al. (2022), *An Introduction to Python Programming
for Scientists and Engineers.*
```

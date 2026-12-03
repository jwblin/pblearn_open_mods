---
id: intro_pfs_practice.conditionals_bool_ops27
type: code
title: Printing a status for a reactor with an if/else
teaches: conditionals_bool_ops
requires: booleans_operators, conditionals
---
A reactor's pressure reads `137.3` kPa (the limit is `138.4`) and its temperature reads `98.4` degrees Celsius (the limit is `89.4`). Assign `pressure` the value `137.3` and `temperature` the value `98.4`. Using `if`/`else`, print `ALERT` if either exceeds its own limit (combine with `or`); otherwise print `OK`.

```starter
# your code here
```

```expected
ALERT
```

```tests
assert pressure == 137.3
assert temperature == 98.4
```

```solution
pressure = 137.3
temperature = 98.4
if pressure > 138.4 or temperature > 89.4:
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

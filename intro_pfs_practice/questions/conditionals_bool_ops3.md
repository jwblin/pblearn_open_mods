---
id: intro_pfs_practice.conditionals_bool_ops3
type: code
title: Printing a status for a furnace with an if/else
teaches: conditionals_bool_ops
requires: booleans_operators, conditionals
---
A furnace's temperature reads `53.3` degrees Celsius (the limit is `55.6`) and its oxygen level reads `117.7` percent (the limit is `115.0`). Assign `temperature` the value `53.3` and `oxygen_level` the value `117.7`. Using `if`/`else`, print `ALERT` if either exceeds its own limit (combine with `or`); otherwise print `OK`.

```starter
# your code here
```

```expected
ALERT
```

```tests
assert temperature == 53.3
assert oxygen_level == 117.7
```

```solution
temperature = 53.3
oxygen_level = 117.7
if temperature > 55.6 or oxygen_level > 115.0:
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

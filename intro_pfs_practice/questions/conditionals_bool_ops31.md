---
id: intro_pfs_practice.conditionals_bool_ops31
type: code
title: Printing a status for a satellite with an if/else
teaches: conditionals_bool_ops
requires: booleans_operators, conditionals
---
A satellite's battery level reads `105.9` percent (the limit is `108.9`) and its temperature reads `122.9` degrees Celsius (the limit is `109.8`). Assign `battery_level` the value `105.9` and `temperature` the value `122.9`. Using `if`/`else`, print `ALERT` if either exceeds its own limit (combine with `or`); otherwise print `OK`.

```starter
# your code here
```

```expected
ALERT
```

```tests
assert battery_level == 105.9
assert temperature == 122.9
```

```solution
battery_level = 105.9
temperature = 122.9
if battery_level > 108.9 or temperature > 109.8:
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

---
id: intro_pfs_practice.conditionals_bool_ops11
type: code
title: Printing a status for a solar array with an if/else
teaches: conditionals_bool_ops
requires: booleans_operators, conditionals
---
A solar array's output reads `101.9` kW (the limit is `118.0`) and its temperature reads `109.3` degrees Celsius (the limit is `95.0`). Assign `output` the value `101.9` and `temperature` the value `109.3`. Using `if`/`else`, print `ALERT` if either exceeds its own limit (combine with `or`); otherwise print `OK`.

```starter
# your code here
```

```expected
ALERT
```

```tests
assert output == 101.9
assert temperature == 109.3
```

```solution
output = 101.9
temperature = 109.3
if output > 118.0 or temperature > 95.0:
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

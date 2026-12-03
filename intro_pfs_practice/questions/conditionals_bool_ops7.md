---
id: intro_pfs_practice.conditionals_bool_ops7
type: code
title: Printing a status for a drone with an if/else
teaches: conditionals_bool_ops
requires: booleans_operators, conditionals
---
A drone's altitude reads `64.7` m (the limit is `71.6`) and its battery level reads `84.2` percent (the limit is `67.7`). Assign `altitude` the value `64.7` and `battery_level` the value `84.2`. Using `if`/`else`, print `ALERT` if either exceeds its own limit (combine with `or`); otherwise print `OK`.

```starter
# your code here
```

```expected
ALERT
```

```tests
assert altitude == 64.7
assert battery_level == 84.2
```

```solution
altitude = 64.7
battery_level = 84.2
if altitude > 71.6 or battery_level > 67.7:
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

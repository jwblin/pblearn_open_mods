---
id: intro_pfs_practice.conditionals_bool_ops15
type: code
title: Printing a status for a river gauge with an if/else
teaches: conditionals_bool_ops
requires: booleans_operators, conditionals
---
A river gauge's level reads `40.4` m (the limit is `55.9`) and its flow rate reads `162.1` m3/s (the limit is `150.2`). Assign `level` the value `40.4` and `flow_rate` the value `162.1`. Using `if`/`else`, print `ALERT` if either exceeds its own limit (combine with `or`); otherwise print `OK`.

```starter
# your code here
```

```expected
ALERT
```

```tests
assert level == 40.4
assert flow_rate == 162.1
```

```solution
level = 40.4
flow_rate = 162.1
if level > 55.9 or flow_rate > 150.2:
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

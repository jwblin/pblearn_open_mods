---
id: intro_pfs_practice.conditionals_bool_ops35
type: code
title: Printing a status for a pipeline with an if/else
teaches: conditionals_bool_ops
requires: booleans_operators, conditionals
---
A pipeline's pressure reads `136.3` psi (the limit is `142.1`) and its flow rate reads `79.9` L/min (the limit is `72.3`). Assign `pressure` the value `136.3` and `flow_rate` the value `79.9`. Using `if`/`else`, print `ALERT` if either exceeds its own limit (combine with `or`); otherwise print `OK`.

```starter
# your code here
```

```expected
ALERT
```

```tests
assert pressure == 136.3
assert flow_rate == 79.9
```

```solution
pressure = 136.3
flow_rate = 79.9
if pressure > 142.1 or flow_rate > 72.3:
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

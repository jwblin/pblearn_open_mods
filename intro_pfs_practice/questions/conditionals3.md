---
id: intro_pfs_practice.conditionals3
type: code
title: Raising an alarm on a pump threshold
teaches: conditionals
requires: booleans
---
A pump's flow rate reads `402.0` L/min. The safe limit is `381.4` L/min. Assign `flow_rate` the value `402.0`. Print `ALERT` only if `flow_rate` exceeds the safe limit.

```starter
# your code here
```

```expected
ALERT
```

```tests
assert flow_rate == 402.0
```

```solution
flow_rate = 402.0
if flow_rate > 381.4:
    print("ALERT")
```

```learn_more
For more information on branching statements, see Section 6.2.4 in
Lin et al. (2022), *An Introduction to Python Programming for
Scientists and Engineers.*
```

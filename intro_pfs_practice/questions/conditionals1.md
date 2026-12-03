---
id: intro_pfs_practice.conditionals1
type: code
title: Raising an alarm on a reactor threshold
teaches: conditionals
requires: booleans
---
A reactor's pressure reads `339.4` kPa. The safe limit is `337.7` kPa. Assign `pressure` the value `339.4`. Print `ALERT` only if `pressure` exceeds the safe limit.

```starter
# your code here
```

```expected
ALERT
```

```tests
assert pressure == 339.4
```

```solution
pressure = 339.4
if pressure > 337.7:
    print("ALERT")
```

```learn_more
For more information on branching statements, see Section 6.2.4 in
Lin et al. (2022), *An Introduction to Python Programming for
Scientists and Engineers.*
```

---
id: intro_pfs_practice.conditionals9
type: code
title: Raising an alarm on a pipeline threshold
teaches: conditionals
requires: booleans
---
A pipeline's pressure reads `167.3` psi. The safe limit is `149.2` psi. Assign `pressure` the value `167.3`. Print `ALERT` only if `pressure` exceeds the safe limit.

```starter
# your code here
```

```expected
ALERT
```

```tests
assert pressure == 167.3
```

```solution
pressure = 167.3
if pressure > 149.2:
    print("ALERT")
```

```learn_more
For more information on branching statements, see Section 6.2.4 in
Lin et al. (2022), *An Introduction to Python Programming for
Scientists and Engineers.*
```

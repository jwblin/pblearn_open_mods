---
id: intro_pfs_practice.conditionals5
type: code
title: Raising an alarm on a satellite threshold
teaches: conditionals
requires: booleans
---
A satellite's battery level reads `241.8` percent. The safe limit is `239.9` percent. Assign `battery_level` the value `241.8`. Print `ALERT` only if `battery_level` exceeds the safe limit.

```starter
# your code here
```

```expected
ALERT
```

```tests
assert battery_level == 241.8
```

```solution
battery_level = 241.8
if battery_level > 239.9:
    print("ALERT")
```

```learn_more
For more information on branching statements, see Section 6.2.4 in
Lin et al. (2022), *An Introduction to Python Programming for
Scientists and Engineers.*
```

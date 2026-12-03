---
id: intro_pfs_practice.conditionals35
type: code
title: Classifying a rocket stage reading into three bands
teaches: conditionals
requires: booleans
---
A rocket stage's fuel pct reads `59.5` percent. Readings below `34.8` are `LOW`, readings above `119.7` are `HIGH`, and anything else is `NORMAL`. Assign `fuel_pct` the value `59.5`. Using `if`/`elif`/`else`, print the correct one-word classification.

```starter
# your code here
```

```expected
NORMAL
```

```tests
assert fuel_pct == 59.5
```

```solution
fuel_pct = 59.5
if fuel_pct < 34.8:
    print("LOW")
elif fuel_pct > 119.7:
    print("HIGH")
else:
    print("NORMAL")
```

```learn_more
For more information on branching statements, see Section 6.2.4 in
Lin et al. (2022), *An Introduction to Python Programming for
Scientists and Engineers.*
```

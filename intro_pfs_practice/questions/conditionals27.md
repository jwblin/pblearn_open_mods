---
id: intro_pfs_practice.conditionals27
type: code
title: Classifying a hatchery tank reading into three bands
teaches: conditionals
requires: booleans
---
A hatchery tank's oxygen reads `80.7` mg/L. Readings below `56.5` are `LOW`, readings above `92.8` are `HIGH`, and anything else is `NORMAL`. Assign `oxygen` the value `80.7`. Using `if`/`elif`/`else`, print the correct one-word classification.

```starter
# your code here
```

```expected
NORMAL
```

```tests
assert oxygen == 80.7
```

```solution
oxygen = 80.7
if oxygen < 56.5:
    print("LOW")
elif oxygen > 92.8:
    print("HIGH")
else:
    print("NORMAL")
```

```learn_more
For more information on branching statements, see Section 6.2.4 in
Lin et al. (2022), *An Introduction to Python Programming for
Scientists and Engineers.*
```

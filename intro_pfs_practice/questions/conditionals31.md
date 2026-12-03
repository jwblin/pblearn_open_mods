---
id: intro_pfs_practice.conditionals31
type: code
title: Classifying a wind tunnel reading into three bands
teaches: conditionals
requires: booleans
---
A wind tunnel's airspeed reads `45.9` m/s. Readings below `21.9` are `LOW`, readings above `102.8` are `HIGH`, and anything else is `NORMAL`. Assign `airspeed` the value `45.9`. Using `if`/`elif`/`else`, print the correct one-word classification.

```starter
# your code here
```

```expected
NORMAL
```

```tests
assert airspeed == 45.9
```

```solution
airspeed = 45.9
if airspeed < 21.9:
    print("LOW")
elif airspeed > 102.8:
    print("HIGH")
else:
    print("NORMAL")
```

```learn_more
For more information on branching statements, see Section 6.2.4 in
Lin et al. (2022), *An Introduction to Python Programming for
Scientists and Engineers.*
```

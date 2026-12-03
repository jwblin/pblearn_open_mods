---
id: intro_pfs_practice.conditionals29
type: code
title: Classifying a telescope array reading into three bands
teaches: conditionals
requires: booleans
---
A telescope array's wind speed reads `98.3` km/h. Readings below `58.4` are `LOW`, readings above `119.4` are `HIGH`, and anything else is `NORMAL`. Assign `wind_speed` the value `98.3`. Using `if`/`elif`/`else`, print the correct one-word classification.

```starter
# your code here
```

```expected
NORMAL
```

```tests
assert wind_speed == 98.3
```

```solution
wind_speed = 98.3
if wind_speed < 58.4:
    print("LOW")
elif wind_speed > 119.4:
    print("HIGH")
else:
    print("NORMAL")
```

```learn_more
For more information on branching statements, see Section 6.2.4 in
Lin et al. (2022), *An Introduction to Python Programming for
Scientists and Engineers.*
```

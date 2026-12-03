---
id: intro_pfs_practice.conditionals28
type: code
title: Classifying a microbial culture reading into three bands
teaches: conditionals
requires: booleans
---
A microbial culture's ph reads `101.5` pH. Readings below `29.8` are `LOW`, readings above `107.2` are `HIGH`, and anything else is `NORMAL`. Assign `ph` the value `101.5`. Using `if`/`elif`/`else`, print the correct one-word classification.

```starter
# your code here
```

```expected
NORMAL
```

```tests
assert ph == 101.5
```

```solution
ph = 101.5
if ph < 29.8:
    print("LOW")
elif ph > 107.2:
    print("HIGH")
else:
    print("NORMAL")
```

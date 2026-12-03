---
id: intro_pfs_practice.conditionals34
type: code
title: Classifying a wastewater pump reading into three bands
teaches: conditionals
requires: booleans
---
A wastewater pump's flow reads `87.3` L/s. Readings below `74.9` are `LOW`, readings above `112.7` are `HIGH`, and anything else is `NORMAL`. Assign `flow` the value `87.3`. Using `if`/`elif`/`else`, print the correct one-word classification.

```starter
# your code here
```

```expected
NORMAL
```

```tests
assert flow == 87.3
```

```solution
flow = 87.3
if flow < 74.9:
    print("LOW")
elif flow > 112.7:
    print("HIGH")
else:
    print("NORMAL")
```

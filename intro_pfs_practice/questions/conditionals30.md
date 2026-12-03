---
id: intro_pfs_practice.conditionals30
type: code
title: Classifying a crop plot reading into three bands
teaches: conditionals
requires: booleans
---
A crop plot's nitrogen reads `87.9` ppm. Readings below `70.6` are `LOW`, readings above `134.5` are `HIGH`, and anything else is `NORMAL`. Assign `nitrogen` the value `87.9`. Using `if`/`elif`/`else`, print the correct one-word classification.

```starter
# your code here
```

```expected
NORMAL
```

```tests
assert nitrogen == 87.9
```

```solution
nitrogen = 87.9
if nitrogen < 70.6:
    print("LOW")
elif nitrogen > 134.5:
    print("HIGH")
else:
    print("NORMAL")
```

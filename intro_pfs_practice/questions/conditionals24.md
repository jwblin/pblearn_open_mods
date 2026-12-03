---
id: intro_pfs_practice.conditionals24
type: code
title: Classifying a power substation reading into three bands
teaches: conditionals
requires: booleans
---
A power substation's load reads `71.8` MW. Readings below `26.1` are `LOW`, readings above `100.2` are `HIGH`, and anything else is `NORMAL`. Assign `load` the value `71.8`. Using `if`/`elif`/`else`, print the correct one-word classification.

```starter
# your code here
```

```expected
NORMAL
```

```tests
assert load == 71.8
```

```solution
load = 71.8
if load < 26.1:
    print("LOW")
elif load > 100.2:
    print("HIGH")
else:
    print("NORMAL")
```

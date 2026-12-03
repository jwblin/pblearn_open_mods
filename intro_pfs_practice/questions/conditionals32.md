---
id: intro_pfs_practice.conditionals32
type: code
title: Classifying a battery cell reading into three bands
teaches: conditionals
requires: booleans
---
A battery cell's voltage reads `128.3` V. Readings below `32.7` are `LOW`, readings above `146.1` are `HIGH`, and anything else is `NORMAL`. Assign `voltage` the value `128.3`. Using `if`/`elif`/`else`, print the correct one-word classification.

```starter
# your code here
```

```expected
NORMAL
```

```tests
assert voltage == 128.3
```

```solution
voltage = 128.3
if voltage < 32.7:
    print("LOW")
elif voltage > 146.1:
    print("HIGH")
else:
    print("NORMAL")
```

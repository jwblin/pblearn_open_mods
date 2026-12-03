---
id: intro_pfs_practice.conditionals26
type: code
title: Classifying a research vessel reading into three bands
teaches: conditionals
requires: booleans
---
A research vessel's hull stress reads `105.5` MPa. Readings below `36.0` are `LOW`, readings above `145.6` are `HIGH`, and anything else is `NORMAL`. Assign `hull_stress` the value `105.5`. Using `if`/`elif`/`else`, print the correct one-word classification.

```starter
# your code here
```

```expected
NORMAL
```

```tests
assert hull_stress == 105.5
```

```solution
hull_stress = 105.5
if hull_stress < 36.0:
    print("LOW")
elif hull_stress > 145.6:
    print("HIGH")
else:
    print("NORMAL")
```

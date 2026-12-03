---
id: intro_pfs_practice.conditionals33
type: code
title: Classifying a conveyor belt reading into three bands
teaches: conditionals
requires: booleans
---
A conveyor belt's load reads `74.5` kg. Readings below `38.9` are `LOW`, readings above `126.2` are `HIGH`, and anything else is `NORMAL`. Assign `load` the value `74.5`. Using `if`/`elif`/`else`, print the correct one-word classification.

```starter
# your code here
```

```expected
NORMAL
```

```tests
assert load == 74.5
```

```solution
load = 74.5
if load < 38.9:
    print("LOW")
elif load > 126.2:
    print("HIGH")
else:
    print("NORMAL")
```

```learn_more
For more information on branching statements, see Section 6.2.4 in
Lin et al. (2022), *An Introduction to Python Programming for
Scientists and Engineers.*
```

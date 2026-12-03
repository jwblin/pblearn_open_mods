---
id: intro_pfs_practice.booleans5
type: code
title: Checking a research vessel's hull stress against a design limit
teaches: booleans
requires: variables
---
A research vessel's reading is `410.0`, checked against a value of `400.0`. Assign `stress` the value `410.0` and `design_limit` the value `400.0`. Using a comparison operator, assign `overstressed` the boolean result of whether `stress` exceeds `design_limit`, then print `overstressed`.

```starter
# your code here
```

```expected
True
```

```tests
assert stress == 410.0
assert design_limit == 400.0
assert overstressed is True
```

```solution
stress = 410.0
design_limit = 400.0
overstressed = stress > design_limit
print(overstressed)
```

```learn_more
For more information on booleans, see Section 8.2.2 in Lin et al.
(2022), *An Introduction to Python Programming for Scientists and
Engineers.*
```

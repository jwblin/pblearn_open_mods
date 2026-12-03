---
id: intro_pfs_practice.conditionals10
type: code
title: Raising an alarm on a solar array threshold
teaches: conditionals
requires: booleans
---
A solar array's output reads `415.4` kW. The safe limit is `414.2` kW. Assign `output` the value `415.4`. Print `ALERT` only if `output` exceeds the safe limit.

```starter
# your code here
```

```expected
ALERT
```

```tests
assert output == 415.4
```

```solution
output = 415.4
if output > 414.2:
    print("ALERT")
```

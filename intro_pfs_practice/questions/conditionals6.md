---
id: intro_pfs_practice.conditionals6
type: code
title: Raising an alarm on a drone threshold
teaches: conditionals
requires: booleans
---
A drone's altitude reads `164.1` m. The safe limit is `148.4` m. Assign `altitude` the value `164.1`. Print `ALERT` only if `altitude` exceeds the safe limit.

```starter
# your code here
```

```expected
ALERT
```

```tests
assert altitude == 164.1
```

```solution
altitude = 164.1
if altitude > 148.4:
    print("ALERT")
```

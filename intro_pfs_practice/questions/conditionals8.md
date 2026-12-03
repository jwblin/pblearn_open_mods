---
id: intro_pfs_practice.conditionals8
type: code
title: Raising an alarm on a aquifer threshold
teaches: conditionals
requires: booleans
---
A aquifer's water table reads `359.2` m. The safe limit is `342.4` m. Assign `water_table` the value `359.2`. Print `ALERT` only if `water_table` exceeds the safe limit.

```starter
# your code here
```

```expected
ALERT
```

```tests
assert water_table == 359.2
```

```solution
water_table = 359.2
if water_table > 342.4:
    print("ALERT")
```

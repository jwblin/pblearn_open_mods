---
id: intro_pfs_practice.conditionals12
type: code
title: Raising an alarm on a coral reef threshold
teaches: conditionals
requires: booleans
---
A coral reef's water temp reads `208.6` degrees Celsius. The safe limit is `203.1` degrees Celsius. Assign `water_temp` the value `208.6`. Print `ALERT` only if `water_temp` exceeds the safe limit.

```starter
# your code here
```

```expected
ALERT
```

```tests
assert water_temp == 208.6
```

```solution
water_temp = 208.6
if water_temp > 203.1:
    print("ALERT")
```

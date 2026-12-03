---
id: intro_pfs_practice.conditionals4
type: code
title: Raising an alarm on a turbine threshold
teaches: conditionals
requires: booleans
---
A turbine's rpm reads `455.0` RPM. The safe limit is `451.5` RPM. Assign `rpm` the value `455.0`. Print `ALERT` only if `rpm` exceeds the safe limit.

```starter
# your code here
```

```expected
ALERT
```

```tests
assert rpm == 455.0
```

```solution
rpm = 455.0
if rpm > 451.5:
    print("ALERT")
```

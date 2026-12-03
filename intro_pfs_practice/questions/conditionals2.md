---
id: intro_pfs_practice.conditionals2
type: code
title: Raising an alarm on a furnace threshold
teaches: conditionals
requires: booleans
---
A furnace's temperature reads `181.3` degrees Celsius. The safe limit is `173.8` degrees Celsius. Assign `temperature` the value `181.3`. Print `ALERT` only if `temperature` exceeds the safe limit.

```starter
# your code here
```

```expected
ALERT
```

```tests
assert temperature == 181.3
```

```solution
temperature = 181.3
if temperature > 173.8:
    print("ALERT")
```

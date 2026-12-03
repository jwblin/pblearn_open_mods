---
id: intro_pfs_practice.conditionals18
type: code
title: Reporting status against a vineyard limit
teaches: conditionals
requires: booleans
---
A vineyard's soil moisture reads `203.3` percent. The limit is `220.3` percent. Assign `soil_moisture` the value `203.3`. If `soil_moisture` exceeds the limit, print `ALERT`; otherwise print `NORMAL`.

```starter
# your code here
```

```expected
NORMAL
```

```tests
assert soil_moisture == 203.3
```

```solution
soil_moisture = 203.3
if soil_moisture > 220.3:
    print("ALERT")
else:
    print("NORMAL")
```

---
id: intro_pfs_practice.conditionals16
type: code
title: Reporting status against a cold storage limit
teaches: conditionals
requires: booleans
---
A cold storage's temperature reads `391.0` degrees Celsius. The limit is `413.2` degrees Celsius. Assign `temperature` the value `391.0`. If `temperature` exceeds the limit, print `ALERT`; otherwise print `NORMAL`.

```starter
# your code here
```

```expected
NORMAL
```

```tests
assert temperature == 391.0
```

```solution
temperature = 391.0
if temperature > 413.2:
    print("ALERT")
else:
    print("NORMAL")
```

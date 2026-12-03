---
id: intro_pfs_practice.conditionals22
type: code
title: Reporting status against a glacier survey limit
teaches: conditionals
requires: booleans
---
A glacier survey's melt rate reads `143.2` mm/day. The limit is `152.6` mm/day. Assign `melt_rate` the value `143.2`. If `melt_rate` exceeds the limit, print `ALERT`; otherwise print `NORMAL`.

```starter
# your code here
```

```expected
NORMAL
```

```tests
assert melt_rate == 143.2
```

```solution
melt_rate = 143.2
if melt_rate > 152.6:
    print("ALERT")
else:
    print("NORMAL")
```

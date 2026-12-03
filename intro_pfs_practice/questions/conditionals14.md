---
id: intro_pfs_practice.conditionals14
type: code
title: Reporting status against a river gauge limit
teaches: conditionals
requires: booleans
---
A river gauge's level reads `87.9` m. The limit is `91.7` m. Assign `level` the value `87.9`. If `level` exceeds the limit, print `ALERT`; otherwise print `NORMAL`.

```starter
# your code here
```

```expected
NORMAL
```

```tests
assert level == 87.9
```

```solution
level = 87.9
if level > 91.7:
    print("ALERT")
else:
    print("NORMAL")
```

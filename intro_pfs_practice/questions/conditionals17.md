---
id: intro_pfs_practice.conditionals17
type: code
title: Reporting status against a quarry limit
teaches: conditionals
requires: booleans
---
A quarry's dust level reads `262.1` mg/m3. The limit is `291.3` mg/m3. Assign `dust_level` the value `262.1`. If `dust_level` exceeds the limit, print `ALERT`; otherwise print `NORMAL`.

```starter
# your code here
```

```expected
NORMAL
```

```tests
assert dust_level == 262.1
```

```solution
dust_level = 262.1
if dust_level > 291.3:
    print("ALERT")
else:
    print("NORMAL")
```

```learn_more
For more information on branching statements, see Section 6.2.4 in
Lin et al. (2022), *An Introduction to Python Programming for
Scientists and Engineers.*
```

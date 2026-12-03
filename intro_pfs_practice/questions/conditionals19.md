---
id: intro_pfs_practice.conditionals19
type: code
title: Reporting status against a wastewater plant limit
teaches: conditionals
requires: booleans
---
A wastewater plant's ph reads `404.3` pH. The limit is `423.2` pH. Assign `ph` the value `404.3`. If `ph` exceeds the limit, print `ALERT`; otherwise print `NORMAL`.

```starter
# your code here
```

```expected
NORMAL
```

```tests
assert ph == 404.3
```

```solution
ph = 404.3
if ph > 423.2:
    print("ALERT")
else:
    print("NORMAL")
```

```learn_more
For more information on branching statements, see Section 6.2.4 in
Lin et al. (2022), *An Introduction to Python Programming for
Scientists and Engineers.*
```

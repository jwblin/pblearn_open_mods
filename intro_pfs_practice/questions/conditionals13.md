---
id: intro_pfs_practice.conditionals13
type: code
title: Reporting status against a seismic station limit
teaches: conditionals
requires: booleans
---
A seismic station's amplitude reads `469.9` mm. The limit is `480.7` mm. Assign `amplitude` the value `469.9`. If `amplitude` exceeds the limit, print `ALERT`; otherwise print `NORMAL`.

```starter
# your code here
```

```expected
NORMAL
```

```tests
assert amplitude == 469.9
```

```solution
amplitude = 469.9
if amplitude > 480.7:
    print("ALERT")
else:
    print("NORMAL")
```

```learn_more
For more information on branching statements, see Section 6.2.4 in
Lin et al. (2022), *An Introduction to Python Programming for
Scientists and Engineers.*
```

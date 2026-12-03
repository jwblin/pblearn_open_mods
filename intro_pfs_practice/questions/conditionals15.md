---
id: intro_pfs_practice.conditionals15
type: code
title: Reporting status against a incubator limit
teaches: conditionals
requires: booleans
---
A incubator's temperature reads `412.9` degrees Celsius. The limit is `431.4` degrees Celsius. Assign `temperature` the value `412.9`. If `temperature` exceeds the limit, print `ALERT`; otherwise print `NORMAL`.

```starter
# your code here
```

```expected
NORMAL
```

```tests
assert temperature == 412.9
```

```solution
temperature = 412.9
if temperature > 431.4:
    print("ALERT")
else:
    print("NORMAL")
```

```learn_more
For more information on branching statements, see Section 6.2.4 in
Lin et al. (2022), *An Introduction to Python Programming for
Scientists and Engineers.*
```

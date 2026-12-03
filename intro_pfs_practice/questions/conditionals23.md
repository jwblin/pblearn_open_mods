---
id: intro_pfs_practice.conditionals23
type: code
title: Reporting status against a drilling rig limit
teaches: conditionals
requires: booleans
---
A drilling rig's torque reads `78.1` N*m. The limit is `85.9` N*m. Assign `torque` the value `78.1`. If `torque` exceeds the limit, print `ALERT`; otherwise print `NORMAL`.

```starter
# your code here
```

```expected
NORMAL
```

```tests
assert torque == 78.1
```

```solution
torque = 78.1
if torque > 85.9:
    print("ALERT")
else:
    print("NORMAL")
```

```learn_more
For more information on branching statements, see Section 6.2.4 in
Lin et al. (2022), *An Introduction to Python Programming for
Scientists and Engineers.*
```

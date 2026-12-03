---
id: intro_pfs_practice.conditionals7
type: code
title: Raising an alarm on a greenhouse threshold
teaches: conditionals
requires: booleans
---
A greenhouse's humidity reads `68.7` percent. The safe limit is `61.9` percent. Assign `humidity` the value `68.7`. Print `ALERT` only if `humidity` exceeds the safe limit.

```starter
# your code here
```

```expected
ALERT
```

```tests
assert humidity == 68.7
```

```solution
humidity = 68.7
if humidity > 61.9:
    print("ALERT")
```

```learn_more
For more information on branching statements, see Section 6.2.4 in
Lin et al. (2022), *An Introduction to Python Programming for
Scientists and Engineers.*
```

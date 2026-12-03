---
id: intro_pfs_practice.booleans_operators1
type: code
title: Determining if a valve still needs inspection
teaches: booleans_operators
requires: booleans
---
A piece of equipment's status flag `is_inspected` is `True`. Assign `is_inspected` the value `True`, then assign `needs_inspection` the boolean result of inverting `is_inspected`, then print `needs_inspection`.

```starter
# your code here
```

```expected
False
```

```tests
assert is_inspected is True
assert needs_inspection is False
```

```solution
is_inspected = True
needs_inspection = not is_inspected
print(needs_inspection)
```

```learn_more
For more information on boolean operators, see Section 8.2.2 in
Lin et al. (2022), *An Introduction to Python Programming for
Scientists and Engineers.*
```

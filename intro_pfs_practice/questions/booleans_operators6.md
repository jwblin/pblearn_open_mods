---
id: intro_pfs_practice.booleans_operators6
type: code
title: Determining if a weld passed inspection
teaches: booleans_operators
requires: booleans
---
A piece of equipment's status flag `has_defect` is `False`. Assign `has_defect` the value `False`, then assign `passed_inspection` the boolean result of inverting `has_defect`, then print `passed_inspection`.

```starter
# your code here
```

```expected
True
```

```tests
assert has_defect is False
assert passed_inspection is True
```

```solution
has_defect = False
passed_inspection = not has_defect
print(passed_inspection)
```

```learn_more
For more information on boolean operators, see Section 8.2.2 in
Lin et al. (2022), *An Introduction to Python Programming for
Scientists and Engineers.*
```

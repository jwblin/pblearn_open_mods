---
id: intro_pfs_practice.booleans_operators5
type: code
title: Determining if a pump is disabled
teaches: booleans_operators
requires: booleans
---
A piece of equipment's status flag `is_enabled` is `True`. Assign `is_enabled` the value `True`, then assign `is_disabled` the boolean result of inverting `is_enabled`, then print `is_disabled`.

```starter
# your code here
```

```expected
False
```

```tests
assert is_enabled is True
assert is_disabled is False
```

```solution
is_enabled = True
is_disabled = not is_enabled
print(is_disabled)
```

```learn_more
For more information on boolean operators, see Section 8.2.2 in
Lin et al. (2022), *An Introduction to Python Programming for
Scientists and Engineers.*
```

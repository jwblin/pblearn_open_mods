---
id: intro_pfs_practice.list_operations37
type: code
title: Inserting a core depth at a specific position
teaches: list_operations
requires: lists
---
Assign `depths` the list `[43.3, 35.1, 13.8, 19.0]`. A missed reading, `18.4`, needs to be inserted at index `1` without overwriting anything. Use `.insert()`, then print `depths`.

```starter
# your code here
```

```expected
[43.3, 18.4, 35.1, 13.8, 19.0]
```

```tests
assert depths == [43.3, 18.4, 35.1, 13.8, 19.0]
```

```solution
depths = [43.3, 35.1, 13.8, 19.0]
depths.insert(1, 18.4)
print(depths)
```

```learn_more
For more information on lists as objects and list methods, see
Section 9.2.3 in Lin et al. (2022), *An Introduction to Python
Programming for Scientists and Engineers.*
```

---
id: intro_pfs_practice.list_operations27
type: code
title: Inserting a flow rate at a specific position
teaches: list_operations
requires: lists
---
Assign `flows` the list `[19.1, 28.8, 47.7, 34.8]`. A missed reading, `23.4`, needs to be inserted at index `0` without overwriting anything. Use `.insert()`, then print `flows`.

```starter
# your code here
```

```expected
[23.4, 19.1, 28.8, 47.7, 34.8]
```

```tests
assert flows == [23.4, 19.1, 28.8, 47.7, 34.8]
```

```solution
flows = [19.1, 28.8, 47.7, 34.8]
flows.insert(0, 23.4)
print(flows)
```

```learn_more
For more information on lists as objects and list methods, see
Section 9.2.3 in Lin et al. (2022), *An Introduction to Python
Programming for Scientists and Engineers.*
```

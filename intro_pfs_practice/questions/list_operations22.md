---
id: intro_pfs_practice.list_operations22
type: code
title: Inserting a seismic reading at a specific position
teaches: list_operations
requires: lists
---
Assign `seismic` the list `[37.2, 20.5, 45.9, 25.3]`. A missed reading, `23.0`, needs to be inserted at index `1` without overwriting anything. Use `.insert()`, then print `seismic`.

```starter
# your code here
```

```expected
[37.2, 23.0, 20.5, 45.9, 25.3]
```

```tests
assert seismic == [37.2, 23.0, 20.5, 45.9, 25.3]
```

```solution
seismic = [37.2, 20.5, 45.9, 25.3]
seismic.insert(1, 23.0)
print(seismic)
```

```learn_more
For more information on lists as objects and list methods, see
Section 9.2.3 in Lin et al. (2022), *An Introduction to Python
Programming for Scientists and Engineers.*
```

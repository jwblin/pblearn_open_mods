---
id: intro_pfs_practice.list_operations6
type: code
title: Building a list of seismic readings one at a time
teaches: list_operations
requires: lists
---
A series of seismic readings arrive one at a time and need to be collected into a single list. Assign `seismic` an empty list, then add `11.9`, `31.7`, `47.4` to it, one at a time. Print `seismic`.

```starter
# your code here
```

```expected
[11.9, 31.7, 47.4]
```

```tests
assert seismic == [11.9, 31.7, 47.4]
```

```solution
seismic = []
seismic.append(11.9)
seismic.append(31.7)
seismic.append(47.4)
print(seismic)
```

```learn_more
For more information on lists as objects and list methods, see
Section 9.2.3 in Lin et al. (2022), *An Introduction to Python
Programming for Scientists and Engineers.*
```

---
id: intro_pfs_practice.list_operations5
type: code
title: Building a list of rainfall totals one at a time
teaches: list_operations
requires: lists
---
A series of rainfall totals arrive one at a time and need to be collected into a single list. Assign `rainfall` an empty list, then add `21.8`, `41.5`, `7.1` to it, one at a time. Print `rainfall`.

```starter
# your code here
```

```expected
[21.8, 41.5, 7.1]
```

```tests
assert rainfall == [21.8, 41.5, 7.1]
```

```solution
rainfall = []
rainfall.append(21.8)
rainfall.append(41.5)
rainfall.append(7.1)
print(rainfall)
```

```learn_more
For more information on lists as objects and list methods, see
Section 9.2.3 in Lin et al. (2022), *An Introduction to Python
Programming for Scientists and Engineers.*
```

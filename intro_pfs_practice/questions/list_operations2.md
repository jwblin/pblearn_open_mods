---
id: intro_pfs_practice.list_operations2
type: code
title: Building a list of sensor readings one at a time
teaches: list_operations
requires: lists
---
A series of sensor readings arrive one at a time and need to be collected into a single list. Assign `readings` an empty list, then add `4.5`, `27.3`, `18.9` to it, one at a time. Print `readings`.

```starter
# your code here
```

```expected
[4.5, 27.3, 18.9]
```

```tests
assert readings == [4.5, 27.3, 18.9]
```

```solution
readings = []
readings.append(4.5)
readings.append(27.3)
readings.append(18.9)
print(readings)
```

```learn_more
For more information on lists as objects and list methods, see
Section 9.2.3 in Lin et al. (2022), *An Introduction to Python
Programming for Scientists and Engineers.*
```

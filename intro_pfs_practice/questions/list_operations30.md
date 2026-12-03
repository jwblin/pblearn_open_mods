---
id: intro_pfs_practice.list_operations30
type: code
title: Removing an item from a list of sensor readings by index
teaches: list_operations
requires: lists
---
Assign `readings` the list `[4.3, 11.2, 9.0, 17.7]`. A reading at index `0` is known to be bad. Remove it using `.pop(0)`, assigning the removed value to `bad`. Print `readings`.

```starter
# your code here
```

```expected
[11.2, 9.0, 17.7]
```

```tests
assert readings == [11.2, 9.0, 17.7]
assert bad == 4.3
```

```solution
readings = [4.3, 11.2, 9.0, 17.7]
bad = readings.pop(0)
print(readings)
```

```learn_more
For more information on lists as objects and list methods, see
Section 9.2.3 in Lin et al. (2022), *An Introduction to Python
Programming for Scientists and Engineers.*
```

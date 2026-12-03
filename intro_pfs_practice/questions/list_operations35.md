---
id: intro_pfs_practice.list_operations35
type: code
title: Removing an item from a list of wind speeds by index
teaches: list_operations
requires: lists
---
Assign `speeds` the list `[14.0, 41.6, 8.9, 2.1]`. A reading at index `2` is known to be bad. Remove it using `.pop(2)`, assigning the removed value to `bad`. Print `speeds`.

```starter
# your code here
```

```expected
[14.0, 41.6, 2.1]
```

```tests
assert speeds == [14.0, 41.6, 2.1]
assert bad == 8.9
```

```solution
speeds = [14.0, 41.6, 8.9, 2.1]
bad = speeds.pop(2)
print(speeds)
```

```learn_more
For more information on lists as objects and list methods, see
Section 9.2.3 in Lin et al. (2022), *An Introduction to Python
Programming for Scientists and Engineers.*
```

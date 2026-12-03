---
id: intro_pfs_practice.list_operations23
type: code
title: Removing a wind speed by value
teaches: list_operations
requires: lists
---
Assign `speeds` the list `[27.9, 44.3, 41.1, 43.3, 14.6]`. The reading `43.3` is known to be a duplicate transmission error. Remove the first occurrence of that value using `.remove()`, then print `speeds`.

```starter
# your code here
```

```expected
[27.9, 44.3, 41.1, 14.6]
```

```tests
assert speeds == [27.9, 44.3, 41.1, 14.6]
```

```solution
speeds = [27.9, 44.3, 41.1, 43.3, 14.6]
speeds.remove(43.3)
print(speeds)
```

```learn_more
For more information on lists as objects and list methods, see
Section 9.2.3 in Lin et al. (2022), *An Introduction to Python
Programming for Scientists and Engineers.*
```

---
id: intro_pfs_practice.list_operations33
type: code
title: Removing a rainfall total by value
teaches: list_operations
requires: lists
---
Assign `rainfall` the list `[24.2, 6.7, 24.9, 48.9, 24.5]`. The reading `24.9` is known to be a duplicate transmission error. Remove the first occurrence of that value using `.remove()`, then print `rainfall`.

```starter
# your code here
```

```expected
[24.2, 6.7, 48.9, 24.5]
```

```tests
assert rainfall == [24.2, 6.7, 48.9, 24.5]
```

```solution
rainfall = [24.2, 6.7, 24.9, 48.9, 24.5]
rainfall.remove(24.9)
print(rainfall)
```

```learn_more
For more information on lists as objects and list methods, see
Section 9.2.3 in Lin et al. (2022), *An Introduction to Python
Programming for Scientists and Engineers.*
```

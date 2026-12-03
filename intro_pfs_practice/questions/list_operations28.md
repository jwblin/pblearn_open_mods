---
id: intro_pfs_practice.list_operations28
type: code
title: Removing a radiation count by value
teaches: list_operations
requires: lists
---
Assign `counts` the list `[43.7, 47.6, 34.3, 28.4, 20.5]`. The reading `28.4` is known to be a duplicate transmission error. Remove the first occurrence of that value using `.remove()`, then print `counts`.

```starter
# your code here
```

```expected
[43.7, 47.6, 34.3, 20.5]
```

```tests
assert counts == [43.7, 47.6, 34.3, 20.5]
```

```solution
counts = [43.7, 47.6, 34.3, 28.4, 20.5]
counts.remove(28.4)
print(counts)
```

```learn_more
For more information on lists as objects and list methods, see
Section 9.2.3 in Lin et al. (2022), *An Introduction to Python
Programming for Scientists and Engineers.*
```

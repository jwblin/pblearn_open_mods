---
id: intro_pfs_practice.list_operations31
type: code
title: Sorting a list of soil samples
teaches: list_operations
requires: lists
---
Assign `samples` the list `[6.0, 28.8, 27.3, 47.5, 31.1]`. Sort it in place from smallest to largest, then print `samples`.

```starter
# your code here
```

```expected
[6.0, 27.3, 28.8, 31.1, 47.5]
```

```tests
assert samples == [6.0, 27.3, 28.8, 31.1, 47.5]
```

```solution
samples = [6.0, 28.8, 27.3, 47.5, 31.1]
samples.sort()
print(samples)
```

```learn_more
For more information on lists as objects and list methods, see
Section 9.2.3 in Lin et al. (2022), *An Introduction to Python
Programming for Scientists and Engineers.*
```

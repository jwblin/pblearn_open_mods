---
id: intro_pfs_practice.list_operations26
type: code
title: Sorting a list of tide heights
teaches: list_operations
requires: lists
---
Assign `heights` the list `[24.8, 29.9, 13.9, 1.2, 21.5]`. Sort it in place from smallest to largest, then print `heights`.

```starter
# your code here
```

```expected
[1.2, 13.9, 21.5, 24.8, 29.9]
```

```tests
assert heights == [1.2, 13.9, 21.5, 24.8, 29.9]
```

```solution
heights = [24.8, 29.9, 13.9, 1.2, 21.5]
heights.sort()
print(heights)
```

```learn_more
For more information on lists as objects and list methods, see
Section 9.2.3 in Lin et al. (2022), *An Introduction to Python
Programming for Scientists and Engineers.*
```

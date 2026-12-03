---
id: intro_pfs_practice.list_operations36
type: code
title: Sorting a list of pH readings
teaches: list_operations
requires: lists
---
Assign `ph` the list `[8.2, 27.6, 2.3, 26.9, 48.9]`. Sort it in place from smallest to largest, then print `ph`.

```starter
# your code here
```

```expected
[2.3, 8.2, 26.9, 27.6, 48.9]
```

```tests
assert ph == [2.3, 8.2, 26.9, 27.6, 48.9]
```

```solution
ph = [8.2, 27.6, 2.3, 26.9, 48.9]
ph.sort()
print(ph)
```

```learn_more
For more information on lists as objects and list methods, see
Section 9.2.3 in Lin et al. (2022), *An Introduction to Python
Programming for Scientists and Engineers.*
```

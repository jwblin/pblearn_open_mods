---
id: intro_pfs_practice.list_operations21
type: code
title: Sorting a list of rainfall totals
teaches: list_operations
requires: lists
---
Assign `rainfall` the list `[18.4, 30.9, 25.2, 11.7, 15.1]`. Sort it in place from smallest to largest, then print `rainfall`.

```starter
# your code here
```

```expected
[11.7, 15.1, 18.4, 25.2, 30.9]
```

```tests
assert rainfall == [11.7, 15.1, 18.4, 25.2, 30.9]
```

```solution
rainfall = [18.4, 30.9, 25.2, 11.7, 15.1]
rainfall.sort()
print(rainfall)
```

```learn_more
For more information on lists as objects and list methods, see
Section 9.2.3 in Lin et al. (2022), *An Introduction to Python
Programming for Scientists and Engineers.*
```

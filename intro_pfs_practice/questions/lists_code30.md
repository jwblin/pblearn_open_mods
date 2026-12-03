---
id: intro_pfs_practice.lists_code30
type: code
title: Reversing a list of wind speeds
teaches: lists
requires: variables
---
Assign `speeds` the list `[46.4, 39.5, 15.0, 35.1, 36.8]`. Print the list in reverse order, without writing a loop.

```starter
# your code here
```

```expected
[36.8, 35.1, 15.0, 39.5, 46.4]
```

```tests
assert speeds == [46.4, 39.5, 15.0, 35.1, 36.8]
```

```solution
speeds = [46.4, 39.5, 15.0, 35.1, 36.8]
print(speeds[::-1])
```

```learn_more
For more information on lists, see Sections 4.2.2 and 9.2.3 in
Lin et al. (2022), *An Introduction to Python Programming for
Scientists and Engineers.*
```

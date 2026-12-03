---
id: intro_pfs_practice.lists_code17
type: code
title: Slicing out the first and last rainfall totals with both bounds given
teaches: lists
requires: variables
---
Assign `rainfall` the list `[42.2, 25.9, 10.7, 19.3, 8.9, 47.7]`. Print every reading except the first and the last, using a slice from index `1` up to index `-1`.

```starter
# your code here
```

```expected
[25.9, 10.7, 19.3, 8.9]
```

```tests
assert rainfall == [42.2, 25.9, 10.7, 19.3, 8.9, 47.7]
```

```solution
rainfall = [42.2, 25.9, 10.7, 19.3, 8.9, 47.7]
print(rainfall[1:-1])
```

```learn_more
For more information on lists, see Sections 4.2.2 and 9.2.3 in
Lin et al. (2022), *An Introduction to Python Programming for
Scientists and Engineers.*
```

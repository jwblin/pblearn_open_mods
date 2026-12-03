---
id: intro_pfs_practice.lists_code15
type: code
title: Slicing the first radiation counts
teaches: lists
requires: variables
---
Assign `counts` the list `[37.8, 38.7, 17.7, 15.4, 8.7, 1.2]`. Print the first `4` readings using slicing.

```starter
# your code here
```

```expected
[37.8, 38.7, 17.7, 15.4]
```

```tests
assert counts == [37.8, 38.7, 17.7, 15.4, 8.7, 1.2]
```

```solution
counts = [37.8, 38.7, 17.7, 15.4, 8.7, 1.2]
print(counts[:4])
```

```learn_more
For more information on lists, see Sections 4.2.2 and 9.2.3 in
Lin et al. (2022), *An Introduction to Python Programming for
Scientists and Engineers.*
```

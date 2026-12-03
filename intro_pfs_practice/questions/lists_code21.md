---
id: intro_pfs_practice.lists_code21
type: code
title: Slicing soil moisture readings with both bounds given
teaches: lists
requires: variables
---
Assign `moisture` the list `[26.9, 30.7, 48.3, 46.5, 38.0, 34.8]`. Print the readings from index `2` up to (but not including) index `4` using slicing.

```starter
# your code here
```

```expected
[48.3, 46.5]
```

```tests
assert moisture == [26.9, 30.7, 48.3, 46.5, 38.0, 34.8]
```

```solution
moisture = [26.9, 30.7, 48.3, 46.5, 38.0, 34.8]
print(moisture[2:4])
```

```learn_more
For more information on lists, see Sections 4.2.2 and 9.2.3 in
Lin et al. (2022), *An Introduction to Python Programming for
Scientists and Engineers.*
```

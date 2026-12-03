---
id: intro_pfs_practice.lists_code20
type: code
title: Slicing vibration readings with both bounds given
teaches: lists
requires: variables
---
Assign `vibration` the list `[36.9, 41.0, 48.9, 27.1, 7.2, 33.3]`. Print the readings from index `1` up to (but not including) index `4` using slicing.

```starter
# your code here
```

```expected
[41.0, 48.9, 27.1]
```

```tests
assert vibration == [36.9, 41.0, 48.9, 27.1, 7.2, 33.3]
```

```solution
vibration = [36.9, 41.0, 48.9, 27.1, 7.2, 33.3]
print(vibration[1:4])
```

```learn_more
For more information on lists, see Sections 4.2.2 and 9.2.3 in
Lin et al. (2022), *An Introduction to Python Programming for
Scientists and Engineers.*
```

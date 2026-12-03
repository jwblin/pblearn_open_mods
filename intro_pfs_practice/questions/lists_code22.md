---
id: intro_pfs_practice.lists_code22
type: code
title: Slicing core sample depths with both bounds given
teaches: lists
requires: variables
---
Assign `depths` the list `[49.8, 32.8, 22.5, 26.4, 6.9, 12.0]`. Print the readings from index `2` up to (but not including) index `3` using slicing.

```starter
# your code here
```

```expected
[22.5]
```

```tests
assert depths == [49.8, 32.8, 22.5, 26.4, 6.9, 12.0]
```

```solution
depths = [49.8, 32.8, 22.5, 26.4, 6.9, 12.0]
print(depths[2:3])
```

```learn_more
For more information on lists, see Sections 4.2.2 and 9.2.3 in
Lin et al. (2022), *An Introduction to Python Programming for
Scientists and Engineers.*
```

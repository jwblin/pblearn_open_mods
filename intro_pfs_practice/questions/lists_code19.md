---
id: intro_pfs_practice.lists_code19
type: code
title: Slicing out the first and last wind speeds with both bounds given
teaches: lists
requires: variables
---
Assign `speeds` the list `[49.3, 40.5, 12.7, 12.8, 28.8, 4.9]`. Print every reading except the first and the last, using a slice from index `1` up to index `-1`.

```starter
# your code here
```

```expected
[40.5, 12.7, 12.8, 28.8]
```

```tests
assert speeds == [49.3, 40.5, 12.7, 12.8, 28.8, 4.9]
```

```solution
speeds = [49.3, 40.5, 12.7, 12.8, 28.8, 4.9]
print(speeds[1:-1])
```

```learn_more
For more information on lists, see Sections 4.2.2 and 9.2.3 in
Lin et al. (2022), *An Introduction to Python Programming for
Scientists and Engineers.*
```

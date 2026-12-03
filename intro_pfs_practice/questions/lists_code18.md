---
id: intro_pfs_practice.lists_code18
type: code
title: Slicing out the first and last pressure readings with both bounds given
teaches: lists
requires: variables
---
Assign `pressures` the list `[46.2, 46.0, 30.3, 24.9, 6.5, 18.8]`. Print every reading except the first and the last, using a slice from index `1` up to index `-1`.

```starter
# your code here
```

```expected
[46.0, 30.3, 24.9, 6.5]
```

```tests
assert pressures == [46.2, 46.0, 30.3, 24.9, 6.5, 18.8]
```

```solution
pressures = [46.2, 46.0, 30.3, 24.9, 6.5, 18.8]
print(pressures[1:-1])
```

```learn_more
For more information on lists, see Sections 4.2.2 and 9.2.3 in
Lin et al. (2022), *An Introduction to Python Programming for
Scientists and Engineers.*
```

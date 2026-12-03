---
id: intro_pfs_practice.lists_code27
type: code
title: Slicing the first rows from a grid of temperature readings
teaches: lists
requires: variables
---
Assign `temps` the list of lists `[[10.3, 23.0], [21.7, 14.6], [13.2, 46.2], [22.7, 43.2]]`. Print the first `2` rows using slicing.

```starter
# your code here
```

```expected
[[10.3, 23.0], [21.7, 14.6]]
```

```tests
assert temps == [[10.3, 23.0], [21.7, 14.6], [13.2, 46.2], [22.7, 43.2]]
```

```solution
temps = [[10.3, 23.0], [21.7, 14.6], [13.2, 46.2], [22.7, 43.2]]
print(temps[:2])
```

```learn_more
For more information on lists, see Sections 4.2.2 and 9.2.3 in
Lin et al. (2022), *An Introduction to Python Programming for
Scientists and Engineers.*
```

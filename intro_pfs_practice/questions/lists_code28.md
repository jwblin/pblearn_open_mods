---
id: intro_pfs_practice.lists_code28
type: code
title: Slicing the first rows from a grid of humidity readings
teaches: lists
requires: variables
---
Assign `humidity` the list of lists `[[3.5, 50.0], [42.0, 48.5], [46.4, 42.6], [9.1, 24.8]]`. Print the first `2` rows using slicing.

```starter
# your code here
```

```expected
[[3.5, 50.0], [42.0, 48.5]]
```

```tests
assert humidity == [[3.5, 50.0], [42.0, 48.5], [46.4, 42.6], [9.1, 24.8]]
```

```solution
humidity = [[3.5, 50.0], [42.0, 48.5], [46.4, 42.6], [9.1, 24.8]]
print(humidity[:2])
```

```learn_more
For more information on lists, see Sections 4.2.2 and 9.2.3 in
Lin et al. (2022), *An Introduction to Python Programming for
Scientists and Engineers.*
```

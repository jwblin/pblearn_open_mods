---
id: intro_pfs_practice.lists_code25
type: code
title: Indexing a grid of voltage readings twice
teaches: lists
requires: variables
---
Assign `voltages` the list of lists `[[12.9, 24.2], [20.9, 5.6], [33.3, 18.4]]` (one row per station, one column per channel). Print the value at row `1`, column `1`.

```starter
# your code here
```

```expected
5.6
```

```tests
assert voltages == [[12.9, 24.2], [20.9, 5.6], [33.3, 18.4]]
```

```solution
voltages = [[12.9, 24.2], [20.9, 5.6], [33.3, 18.4]]
print(voltages[1][1])
```

```learn_more
For more information on lists, see Sections 4.2.2 and 9.2.3 in
Lin et al. (2022), *An Introduction to Python Programming for
Scientists and Engineers.*
```

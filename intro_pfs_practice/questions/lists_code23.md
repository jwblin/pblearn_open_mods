---
id: intro_pfs_practice.lists_code23
type: code
title: Indexing a grid of pH readings twice
teaches: lists
requires: variables
---
Assign `ph` the list of lists `[[29.8, 12.3], [11.8, 4.5], [31.9, 12.2]]` (one row per station, one column per channel). Print the value at row `0`, column `1`.

```starter
# your code here
```

```expected
12.3
```

```tests
assert ph == [[29.8, 12.3], [11.8, 4.5], [31.9, 12.2]]
```

```solution
ph = [[29.8, 12.3], [11.8, 4.5], [31.9, 12.2]]
print(ph[0][1])
```

```learn_more
For more information on lists, see Sections 4.2.2 and 9.2.3 in
Lin et al. (2022), *An Introduction to Python Programming for
Scientists and Engineers.*
```

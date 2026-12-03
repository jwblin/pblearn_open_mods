---
id: intro_pfs_practice.lists_code24
type: code
title: Indexing a grid of tide heights twice
teaches: lists
requires: variables
---
Assign `heights` the list of lists `[[4.5, 12.7], [33.8, 11.5], [7.5, 46.8]]` (one row per station, one column per channel). Print the value at row `2`, column `1`.

```starter
# your code here
```

```expected
46.8
```

```tests
assert heights == [[4.5, 12.7], [33.8, 11.5], [7.5, 46.8]]
```

```solution
heights = [[4.5, 12.7], [33.8, 11.5], [7.5, 46.8]]
print(heights[2][1])
```

```learn_more
For more information on lists, see Sections 4.2.2 and 9.2.3 in
Lin et al. (2022), *An Introduction to Python Programming for
Scientists and Engineers.*
```

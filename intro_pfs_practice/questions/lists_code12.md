---
id: intro_pfs_practice.lists_code12
type: code
title: Correcting two miscalibrated readings in a list of tide heights
teaches: lists
requires: variables
---
Two readings in `[28.5, 13.9, 29.6, 45.0, 20.6]` were miscalibrated: the reading at index `1` should be `26.0`, and the reading at index `4` should be `5.5`. Assign `heights` that list, make both corrections, then print `heights`.

```starter
# your code here
```

```expected
[28.5, 26.0, 29.6, 45.0, 5.5]
```

```tests
assert heights == [28.5, 26.0, 29.6, 45.0, 5.5]
```

```solution
heights = [28.5, 13.9, 29.6, 45.0, 20.6]
heights[1] = 26.0
heights[4] = 5.5
print(heights)
```

```learn_more
For more information on lists, see Sections 4.2.2 and 9.2.3 in
Lin et al. (2022), *An Introduction to Python Programming for
Scientists and Engineers.*
```

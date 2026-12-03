---
id: intro_pfs_practice.tuples24
type: code
title: Returning a min/max pair as a tuple
teaches: tuples
requires: lists
---
Assign `readings` the list `[35.6, 1.5, 23.8, 24.9, 34.4]`. Build the tuple `bounds` containing the smallest and largest values of `readings`, in that order, using `min()` and `max()`. Print `bounds`.

```starter
# your code here
```

```expected
(1.5, 35.6)
```

```tests
assert readings == [35.6, 1.5, 23.8, 24.9, 34.4]
assert bounds == (1.5, 35.6)
```

```solution
readings = [35.6, 1.5, 23.8, 24.9, 34.4]
bounds = (min(readings), max(readings))
print(bounds)
```

```learn_more
For more information on tuples, see Section 4.2.2 in Lin et al.
(2022), *An Introduction to Python Programming for Scientists and
Engineers.*
```

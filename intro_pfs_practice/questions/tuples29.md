---
id: intro_pfs_practice.tuples29
type: code
title: Returning a min/max pair as a tuple
teaches: tuples
requires: lists
---
Assign `readings` the list `[22.6, 1.5, 30.9, 41.7, 19.9]`. Build the tuple `bounds` containing the smallest and largest values of `readings`, in that order, using `min()` and `max()`. Print `bounds`.

```starter
# your code here
```

```expected
(1.5, 41.7)
```

```tests
assert readings == [22.6, 1.5, 30.9, 41.7, 19.9]
assert bounds == (1.5, 41.7)
```

```solution
readings = [22.6, 1.5, 30.9, 41.7, 19.9]
bounds = (min(readings), max(readings))
print(bounds)
```

```learn_more
For more information on tuples, see Section 4.2.2 in Lin et al.
(2022), *An Introduction to Python Programming for Scientists and
Engineers.*
```

---
id: intro_pfs_practice.tuples28
type: code
title: Returning a min/max pair as a tuple
teaches: tuples
requires: lists
---
Assign `readings` the list `[49.8, 30.5, 29.3, 3.1, 8.2]`. Build the tuple `bounds` containing the smallest and largest values of `readings`, in that order, using `min()` and `max()`. Print `bounds`.

```starter
# your code here
```

```expected
(3.1, 49.8)
```

```tests
assert readings == [49.8, 30.5, 29.3, 3.1, 8.2]
assert bounds == (3.1, 49.8)
```

```solution
readings = [49.8, 30.5, 29.3, 3.1, 8.2]
bounds = (min(readings), max(readings))
print(bounds)
```

```learn_more
For more information on tuples, see Section 4.2.2 in Lin et al.
(2022), *An Introduction to Python Programming for Scientists and
Engineers.*
```

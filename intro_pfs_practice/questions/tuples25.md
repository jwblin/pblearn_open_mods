---
id: intro_pfs_practice.tuples25
type: code
title: Returning a min/max pair as a tuple
teaches: tuples
requires: lists
---
Assign `readings` the list `[10.2, 25.9, 49.3, 38.7, 21.5]`. Build the tuple `bounds` containing the smallest and largest values of `readings`, in that order, using `min()` and `max()`. Print `bounds`.

```starter
# your code here
```

```expected
(10.2, 49.3)
```

```tests
assert readings == [10.2, 25.9, 49.3, 38.7, 21.5]
assert bounds == (10.2, 49.3)
```

```solution
readings = [10.2, 25.9, 49.3, 38.7, 21.5]
bounds = (min(readings), max(readings))
print(bounds)
```

```learn_more
For more information on tuples, see Section 4.2.2 in Lin et al.
(2022), *An Introduction to Python Programming for Scientists and
Engineers.*
```

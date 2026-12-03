---
id: intro_pfs_practice.tuples27
type: code
title: Returning a min/max pair as a tuple
teaches: tuples
requires: lists
---
Assign `readings` the list `[48.8, 30.0, 49.9, 2.0, 10.2]`. Build the tuple `bounds` containing the smallest and largest values of `readings`, in that order, using `min()` and `max()`. Print `bounds`.

```starter
# your code here
```

```expected
(2.0, 49.9)
```

```tests
assert readings == [48.8, 30.0, 49.9, 2.0, 10.2]
assert bounds == (2.0, 49.9)
```

```solution
readings = [48.8, 30.0, 49.9, 2.0, 10.2]
bounds = (min(readings), max(readings))
print(bounds)
```

```learn_more
For more information on tuples, see Section 4.2.2 in Lin et al.
(2022), *An Introduction to Python Programming for Scientists and
Engineers.*
```

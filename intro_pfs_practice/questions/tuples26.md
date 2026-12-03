---
id: intro_pfs_practice.tuples26
type: code
title: Returning a min/max pair as a tuple
teaches: tuples
requires: lists
---
Assign `readings` the list `[19.8, 20.3, 49.5, 1.0, 43.4]`. Build the tuple `bounds` containing the smallest and largest values of `readings`, in that order, using `min()` and `max()`. Print `bounds`.

```starter
# your code here
```

```expected
(1.0, 49.5)
```

```tests
assert readings == [19.8, 20.3, 49.5, 1.0, 43.4]
assert bounds == (1.0, 49.5)
```

```solution
readings = [19.8, 20.3, 49.5, 1.0, 43.4]
bounds = (min(readings), max(readings))
print(bounds)
```

```learn_more
For more information on tuples, see Section 4.2.2 in Lin et al.
(2022), *An Introduction to Python Programming for Scientists and
Engineers.*
```

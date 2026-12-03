---
id: intro_pfs_practice.tuples30
type: code
title: Returning a min/max pair as a tuple
teaches: tuples
requires: lists
---
Assign `readings` the list `[4.6, 11.2, 32.2, 1.8, 19.1]`. Build the tuple `bounds` containing the smallest and largest values of `readings`, in that order, using `min()` and `max()`. Print `bounds`.

```starter
# your code here
```

```expected
(1.8, 32.2)
```

```tests
assert readings == [4.6, 11.2, 32.2, 1.8, 19.1]
assert bounds == (1.8, 32.2)
```

```solution
readings = [4.6, 11.2, 32.2, 1.8, 19.1]
bounds = (min(readings), max(readings))
print(bounds)
```

```learn_more
For more information on tuples, see Section 4.2.2 in Lin et al.
(2022), *An Introduction to Python Programming for Scientists and
Engineers.*
```

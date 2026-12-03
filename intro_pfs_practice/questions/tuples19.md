---
id: intro_pfs_practice.tuples19
type: code
title: Converting a tuple to a list so a sensor's position's offsets can be updated
teaches: tuples
requires: lists
---
A sensor's position's calibration offsets are stored as the tuple `(0.23, 0.29, 0.07)`, but the offset at index `0` needs correcting to `0.4`. Assign `offsets` this tuple. Assign `offsets_list` a list built from `offsets`. Assign the item at index `0` of `offsets_list` the value `0.4`. Print `offsets_list`.

```starter
# your code here
```

```expected
[0.4, 0.29, 0.07]
```

```tests
assert offsets == (0.23, 0.29, 0.07)
assert offsets_list == [0.4, 0.29, 0.07]
```

```solution
offsets = (0.23, 0.29, 0.07)
offsets_list = list(offsets)
offsets_list[0] = 0.4
print(offsets_list)
```

```learn_more
For more information on tuples, see Section 4.2.2 in Lin et al.
(2022), *An Introduction to Python Programming for Scientists and
Engineers.*
```

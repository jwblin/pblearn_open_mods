---
id: intro_pfs_practice.tuples21
type: code
title: Converting a tuple to a list so a seismic station's location's offsets can be updated
teaches: tuples
requires: lists
---
A seismic station's location's calibration offsets are stored as the tuple `(0.21, 0.91, 0.47)`, but the offset at index `2` needs correcting to `0.4`. Assign `offsets` this tuple. Assign `offsets_list` a list built from `offsets`. Assign the item at index `2` of `offsets_list` the value `0.4`. Print `offsets_list`.

```starter
# your code here
```

```expected
[0.21, 0.91, 0.4]
```

```tests
assert offsets == (0.21, 0.91, 0.47)
assert offsets_list == [0.21, 0.91, 0.4]
```

```solution
offsets = (0.21, 0.91, 0.47)
offsets_list = list(offsets)
offsets_list[2] = 0.4
print(offsets_list)
```

```learn_more
For more information on tuples, see Section 4.2.2 in Lin et al.
(2022), *An Introduction to Python Programming for Scientists and
Engineers.*
```

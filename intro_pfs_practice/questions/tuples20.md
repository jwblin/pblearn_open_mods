---
id: intro_pfs_practice.tuples20
type: code
title: Converting a tuple to a list so a drone's GPS fix's offsets can be updated
teaches: tuples
requires: lists
---
A drone's GPS fix's calibration offsets are stored as the tuple `(0.85, 0.39, 0.96)`, but the offset at index `2` needs correcting to `0.0`. Assign `offsets` this tuple. Assign `offsets_list` a list built from `offsets`. Assign the item at index `2` of `offsets_list` the value `0.0`. Print `offsets_list`.

```starter
# your code here
```

```expected
[0.85, 0.39, 0.0]
```

```tests
assert offsets == (0.85, 0.39, 0.96)
assert offsets_list == [0.85, 0.39, 0.0]
```

```solution
offsets = (0.85, 0.39, 0.96)
offsets_list = list(offsets)
offsets_list[2] = 0.0
print(offsets_list)
```

```learn_more
For more information on tuples, see Section 4.2.2 in Lin et al.
(2022), *An Introduction to Python Programming for Scientists and
Engineers.*
```

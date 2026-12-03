---
id: intro_pfs_practice.tuples23
type: code
title: Converting a tuple to a list so a telescope's pointing's offsets can be updated
teaches: tuples
requires: lists
---
A telescope's pointing's calibration offsets are stored as the tuple `(0.31, 0.02, 0.41)`, but the offset at index `0` needs correcting to `0.13`. Assign `offsets` this tuple. Assign `offsets_list` a list built from `offsets`. Assign the item at index `0` of `offsets_list` the value `0.13`. Print `offsets_list`.

```starter
# your code here
```

```expected
[0.13, 0.02, 0.41]
```

```tests
assert offsets == (0.31, 0.02, 0.41)
assert offsets_list == [0.13, 0.02, 0.41]
```

```solution
offsets = (0.31, 0.02, 0.41)
offsets_list = list(offsets)
offsets_list[0] = 0.13
print(offsets_list)
```

```learn_more
For more information on tuples, see Section 4.2.2 in Lin et al.
(2022), *An Introduction to Python Programming for Scientists and
Engineers.*
```

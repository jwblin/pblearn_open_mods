---
id: intro_pfs_practice.tuples18
type: code
title: Converting a tuple to a list so a well's coordinates's offsets can be updated
teaches: tuples
requires: lists
---
A well's coordinates's calibration offsets are stored as the tuple `(0.55, 0.93, 0.08)`, but the offset at index `1` needs correcting to `0.32`. Assign `offsets` this tuple. Assign `offsets_list` a list built from `offsets`. Assign the item at index `1` of `offsets_list` the value `0.32`. Print `offsets_list`.

```starter
# your code here
```

```expected
[0.55, 0.32, 0.08]
```

```tests
assert offsets == (0.55, 0.93, 0.08)
assert offsets_list == [0.55, 0.32, 0.08]
```

```solution
offsets = (0.55, 0.93, 0.08)
offsets_list = list(offsets)
offsets_list[1] = 0.32
print(offsets_list)
```

```learn_more
For more information on tuples, see Section 4.2.2 in Lin et al.
(2022), *An Introduction to Python Programming for Scientists and
Engineers.*
```

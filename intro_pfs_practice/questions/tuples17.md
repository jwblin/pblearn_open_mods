---
id: intro_pfs_practice.tuples17
type: code
title: Converting a tuple to a list so a telescope's pointing's offsets can be updated
teaches: tuples
requires: lists
---
A telescope's pointing's calibration offsets are stored as the tuple `(0.5, 0.66, 0.46)`, but the offset at index `1` needs correcting to `0.41`. Assign `offsets` this tuple. Assign `offsets_list` a list built from `offsets`. Assign the item at index `1` of `offsets_list` the value `0.41`. Print `offsets_list`.

```starter
# your code here
```

```expected
[0.5, 0.41, 0.46]
```

```tests
assert offsets == (0.5, 0.66, 0.46)
assert offsets_list == [0.5, 0.41, 0.46]
```

```solution
offsets = (0.5, 0.66, 0.46)
offsets_list = list(offsets)
offsets_list[1] = 0.41
print(offsets_list)
```

```learn_more
For more information on tuples, see Section 4.2.2 in Lin et al.
(2022), *An Introduction to Python Programming for Scientists and
Engineers.*
```

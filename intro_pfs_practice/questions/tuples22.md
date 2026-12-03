---
id: intro_pfs_practice.tuples22
type: code
title: Converting a tuple to a list so a buoy's drift's offsets can be updated
teaches: tuples
requires: lists
---
A buoy's drift's calibration offsets are stored as the tuple `(0.07, 0.63, 0.78)`, but the offset at index `1` needs correcting to `0.34`. Assign `offsets` this tuple. Assign `offsets_list` a list built from `offsets`. Assign the item at index `1` of `offsets_list` the value `0.34`. Print `offsets_list`.

```starter
# your code here
```

```expected
[0.07, 0.34, 0.78]
```

```tests
assert offsets == (0.07, 0.63, 0.78)
assert offsets_list == [0.07, 0.34, 0.78]
```

```solution
offsets = (0.07, 0.63, 0.78)
offsets_list = list(offsets)
offsets_list[1] = 0.34
print(offsets_list)
```

```learn_more
For more information on tuples, see Section 4.2.2 in Lin et al.
(2022), *An Introduction to Python Programming for Scientists and
Engineers.*
```

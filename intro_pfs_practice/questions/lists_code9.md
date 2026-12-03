---
id: intro_pfs_practice.lists_code9
type: code
title: Correcting a miscalibrated reading in a list of core sample depths
teaches: lists
requires: variables
---
A core sample depth at index `1` in `[13.0, 23.7, 14.2, 46.3, 34.7]` was miscalibrated. Assign `depths` that list, then replace the reading at index `1` with `34.5`. Print `depths`.

```starter
# your code here
```

```expected
[13.0, 34.5, 14.2, 46.3, 34.7]
```

```tests
assert depths == [13.0, 34.5, 14.2, 46.3, 34.7]
```

```solution
depths = [13.0, 23.7, 14.2, 46.3, 34.7]
depths[1] = 34.5
print(depths)
```

```learn_more
For more information on lists, see Sections 4.2.2 and 9.2.3 in
Lin et al. (2022), *An Introduction to Python Programming for
Scientists and Engineers.*
```

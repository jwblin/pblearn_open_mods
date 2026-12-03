---
id: intro_pfs_practice.lists_code10
type: code
title: Correcting two miscalibrated readings in a list of salinity readings
teaches: lists
requires: variables
---
Two readings in `[42.3, 39.0, 12.2, 2.6, 16.5]` were miscalibrated: the reading at index `2` should be `11.3`, and the reading at index `0` should be `47.2`. Assign `salinity` that list, make both corrections, then print `salinity`.

```starter
# your code here
```

```expected
[47.2, 39.0, 11.3, 2.6, 16.5]
```

```tests
assert salinity == [47.2, 39.0, 11.3, 2.6, 16.5]
```

```solution
salinity = [42.3, 39.0, 12.2, 2.6, 16.5]
salinity[2] = 11.3
salinity[0] = 47.2
print(salinity)
```

```learn_more
For more information on lists, see Sections 4.2.2 and 9.2.3 in
Lin et al. (2022), *An Introduction to Python Programming for
Scientists and Engineers.*
```

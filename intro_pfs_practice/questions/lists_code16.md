---
id: intro_pfs_practice.lists_code16
type: code
title: Slicing the first pollutant concentrations
teaches: lists
requires: variables
---
Assign `concentrations` the list `[43.9, 13.9, 25.5, 9.8, 45.7, 43.7]`. Print the first `3` readings using slicing.

```starter
# your code here
```

```expected
[43.9, 13.9, 25.5]
```

```tests
assert concentrations == [43.9, 13.9, 25.5, 9.8, 45.7, 43.7]
```

```solution
concentrations = [43.9, 13.9, 25.5, 9.8, 45.7, 43.7]
print(concentrations[:3])
```

```learn_more
For more information on lists, see Sections 4.2.2 and 9.2.3 in
Lin et al. (2022), *An Introduction to Python Programming for
Scientists and Engineers.*
```

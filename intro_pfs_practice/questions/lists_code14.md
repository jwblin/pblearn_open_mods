---
id: intro_pfs_practice.lists_code14
type: code
title: Slicing the first luminosity readings
teaches: lists
requires: variables
---
Assign `luminosity` the list `[26.9, 48.6, 43.2, 1.6, 36.3, 34.4]`. Print the first `4` readings using slicing.

```starter
# your code here
```

```expected
[26.9, 48.6, 43.2, 1.6]
```

```tests
assert luminosity == [26.9, 48.6, 43.2, 1.6, 36.3, 34.4]
```

```solution
luminosity = [26.9, 48.6, 43.2, 1.6, 36.3, 34.4]
print(luminosity[:4])
```

```learn_more
For more information on lists, see Sections 4.2.2 and 9.2.3 in
Lin et al. (2022), *An Introduction to Python Programming for
Scientists and Engineers.*
```

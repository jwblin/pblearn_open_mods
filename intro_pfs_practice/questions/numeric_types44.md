---
id: intro_pfs_practice.numeric_types44
type: code
title: Checking an assay plate number and its concentration
teaches: numeric_types
requires: variables
---

Assign `plate_number` the value `6` and `concentration` the value
`0.75`. Print the type of `plate_number`, then on its own line
print the type of `concentration`.

```starter
# your code here
```

```expected
<class 'int'>
<class 'float'>
```

```tests
assert plate_number == 6 and isinstance(plate_number, int)
assert concentration == 0.75 and isinstance(concentration, float)
```

```solution
plate_number = 6
concentration = 0.75
print(type(plate_number))
print(type(concentration))
```

```learn_more
For more information on the idea of typing, see Section 5.2.7 in
Lin et al. (2022), *An Introduction to Python Programming for
Scientists and Engineers.*
```

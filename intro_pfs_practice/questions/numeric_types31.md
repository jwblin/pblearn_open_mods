---
id: intro_pfs_practice.numeric_types31
type: code
title: Checking a turbine count and a vibration level
teaches: numeric_types
requires: variables
---

Assign `turbine_count` the value `12` and `vibration` the value
`0.04`. Print the type of `turbine_count`, then on its own line
print the type of `vibration`.

```starter
# your code here
```

```expected
<class 'int'>
<class 'float'>
```

```tests
assert turbine_count == 12 and isinstance(turbine_count, int)
assert vibration == 0.04 and isinstance(vibration, float)
```

```solution
turbine_count = 12
vibration = 0.04
print(type(turbine_count))
print(type(vibration))
```

```learn_more
For more information on the idea of typing, see Section 5.2.7 in
Lin et al. (2022), *An Introduction to Python Programming for
Scientists and Engineers.*
```

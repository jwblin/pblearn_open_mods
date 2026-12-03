---
id: intro_pfs_practice.numeric_types33
type: code
title: Checking a satellite id and an orbital altitude
teaches: numeric_types
requires: variables
---

Assign `satellite_id` the value `3` and `altitude` the value
`705.0`. Print the type of `satellite_id`, then on its own line
print the type of `altitude`.

```starter
# your code here
```

```expected
<class 'int'>
<class 'float'>
```

```tests
assert satellite_id == 3 and isinstance(satellite_id, int)
assert altitude == 705.0 and isinstance(altitude, float)
```

```solution
satellite_id = 3
altitude = 705.0
print(type(satellite_id))
print(type(altitude))
```

```learn_more
For more information on the idea of typing, see Section 5.2.7 in
Lin et al. (2022), *An Introduction to Python Programming for
Scientists and Engineers.*
```

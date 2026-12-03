---
id: intro_pfs_practice.numeric_types47
type: code
title: Checking a wind farm turbine number and its power output
teaches: numeric_types
requires: variables
---

Assign `turbine_number` the value `9` and `power` the value
`1850.0`. Print the type of `turbine_number`, then on its own line
print the type of `power`.

```starter
# your code here
```

```expected
<class 'int'>
<class 'float'>
```

```tests
assert turbine_number == 9 and isinstance(turbine_number, int)
assert power == 1850.0 and isinstance(power, float)
```

```solution
turbine_number = 9
power = 1850.0
print(type(turbine_number))
print(type(power))
```

```learn_more
For more information on the idea of typing, see Section 5.2.7 in
Lin et al. (2022), *An Introduction to Python Programming for
Scientists and Engineers.*
```

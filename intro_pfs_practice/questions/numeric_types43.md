---
id: intro_pfs_practice.numeric_types43
type: code
title: Checking a reactor rod number and its temperature
teaches: numeric_types
requires: variables
---

Assign `rod_number` the value `17` and `temperature` the value
`612.3`. Print the type of `rod_number`, then on its own line
print the type of `temperature`.

```starter
# your code here
```

```expected
<class 'int'>
<class 'float'>
```

```tests
assert rod_number == 17 and isinstance(rod_number, int)
assert temperature == 612.3 and isinstance(temperature, float)
```

```solution
rod_number = 17
temperature = 612.3
print(type(rod_number))
print(type(temperature))
```

```learn_more
For more information on the idea of typing, see Section 5.2.7 in
Lin et al. (2022), *An Introduction to Python Programming for
Scientists and Engineers.*
```

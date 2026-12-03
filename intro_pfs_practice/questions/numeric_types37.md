---
id: intro_pfs_practice.numeric_types37
type: code
title: Checking a furnace zone number and its temperature
teaches: numeric_types
requires: variables
---

Assign `zone_number` the value `2` and `temperature` the value
`875.5`. Print the type of `zone_number`, then on its own line
print the type of `temperature`.

```starter
# your code here
```

```expected
<class 'int'>
<class 'float'>
```

```tests
assert zone_number == 2 and isinstance(zone_number, int)
assert temperature == 875.5 and isinstance(temperature, float)
```

```solution
zone_number = 2
temperature = 875.5
print(type(zone_number))
print(type(temperature))
```

```learn_more
For more information on the idea of typing, see Section 5.2.7 in
Lin et al. (2022), *An Introduction to Python Programming for
Scientists and Engineers.*
```

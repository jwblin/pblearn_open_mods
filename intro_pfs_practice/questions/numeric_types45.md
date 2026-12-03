---
id: intro_pfs_practice.numeric_types45
type: code
title: Checking a seismic station number and its magnitude reading
teaches: numeric_types
requires: variables
---

Assign `station_number` the value `23` and `magnitude` the value
`4.1`. Print the type of `station_number`, then on its own line
print the type of `magnitude`.

```starter
# your code here
```

```expected
<class 'int'>
<class 'float'>
```

```tests
assert station_number == 23 and isinstance(station_number, int)
assert magnitude == 4.1 and isinstance(magnitude, float)
```

```solution
station_number = 23
magnitude = 4.1
print(type(station_number))
print(type(magnitude))
```

```learn_more
For more information on the idea of typing, see Section 5.2.7 in
Lin et al. (2022), *An Introduction to Python Programming for
Scientists and Engineers.*
```

---
id: intro_pfs_practice.numeric_types46
type: code
title: Checking a drone flight number and its altitude
teaches: numeric_types
requires: variables
---

Assign `flight_number` the value `15` and `altitude` the value
`120.5`. Print the type of `flight_number`, then on its own line
print the type of `altitude`.

```starter
# your code here
```

```expected
<class 'int'>
<class 'float'>
```

```tests
assert flight_number == 15 and isinstance(flight_number, int)
assert altitude == 120.5 and isinstance(altitude, float)
```

```solution
flight_number = 15
altitude = 120.5
print(type(flight_number))
print(type(altitude))
```

```learn_more
For more information on the idea of typing, see Section 5.2.7 in
Lin et al. (2022), *An Introduction to Python Programming for
Scientists and Engineers.*
```

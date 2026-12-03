---
id: intro_pfs_practice.booleans20
type: code
title: Checking a wind gauge against a storm-warning speed
teaches: booleans
requires: variables
---
A wind gauge reads `58.0` km/h, checked against a storm-warning
speed of `60.0` km/h. Assign `wind_speed` the value `58.0` and
`storm_speed` the value `60.0`. Using a comparison operator, assign
`storm_warning` the boolean result of whether `wind_speed` is at
least `storm_speed`, then print `storm_warning`.

```starter
# your code here
```

```expected
False
```

```tests
assert wind_speed == 58.0
assert storm_speed == 60.0
assert storm_warning is False
```

```solution
wind_speed = 58.0
storm_speed = 60.0
storm_warning = wind_speed >= storm_speed
print(storm_warning)
```

```learn_more
For more information on booleans, see Section 8.2.2 in Lin et al.
(2022), *An Introduction to Python Programming for Scientists and
Engineers.*
```

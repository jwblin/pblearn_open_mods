---
id: intro_pfs_practice.booleans18
type: code
title: Checking a furnace temperature against a trip point
teaches: booleans
requires: variables
---
A furnace reads `842.0` degrees Celsius, checked against a trip
point of `900.0` degrees. Assign `temperature` the value `842.0` and
`trip_point` the value `900.0`. Using a comparison operator, assign
`has_tripped` the boolean result of whether `temperature` is not
equal to `trip_point`, then print `has_tripped`.

```starter
# your code here
```

```expected
True
```

```tests
assert temperature == 842.0
assert trip_point == 900.0
assert has_tripped is True
```

```solution
temperature = 842.0
trip_point = 900.0
has_tripped = temperature != trip_point
print(has_tripped)
```

```learn_more
For more information on booleans, see Section 8.2.2 in Lin et al.
(2022), *An Introduction to Python Programming for Scientists and
Engineers.*
```

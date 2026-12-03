---
id: intro_pfs_practice.tuples15
type: code
title: Unpacking a seismic station's location's tuple into two variables
teaches: tuples
requires: lists
---
A seismic station's location's tuple `(9.4, 17.0)` needs its two coordinates split into separate variables. Assign `location` this tuple. Using tuple unpacking (not indexing), assign `easting` and `northing` from `location` in one line. Print `easting`, then print `northing`.

```starter
# your code here
```

```expected
9.4
17.0
```

```tests
assert location == (9.4, 17.0)
assert easting == 9.4
assert northing == 17.0
```

```solution
location = (9.4, 17.0)
easting, northing = location
print(easting)
print(northing)
```

```learn_more
For more information on tuples, see Section 4.2.2 in Lin et al.
(2022), *An Introduction to Python Programming for Scientists and
Engineers.*
```

---
id: intro_pfs_practice.tuples9
type: code
title: Unpacking a seismic station's location's tuple into two variables
teaches: tuples
requires: lists
---
A seismic station's location's tuple `(19.7, 19.3)` needs its two coordinates split into separate variables. Assign `location` this tuple. Using tuple unpacking (not indexing), assign `easting` and `northing` from `location` in one line. Print `easting`, then print `northing`.

```starter
# your code here
```

```expected
19.7
19.3
```

```tests
assert location == (19.7, 19.3)
assert easting == 19.7
assert northing == 19.3
```

```solution
location = (19.7, 19.3)
easting, northing = location
print(easting)
print(northing)
```

```learn_more
For more information on tuples, see Section 4.2.2 in Lin et al.
(2022), *An Introduction to Python Programming for Scientists and
Engineers.*
```

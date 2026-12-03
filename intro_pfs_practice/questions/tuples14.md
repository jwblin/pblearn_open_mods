---
id: intro_pfs_practice.tuples14
type: code
title: Unpacking a drone's GPS fix's tuple into two variables
teaches: tuples
requires: lists
---
A drone's GPS fix's tuple `(1.6, 9.8)` needs its two coordinates split into separate variables. Assign `fix` this tuple. Using tuple unpacking (not indexing), assign `lat` and `lon` from `fix` in one line. Print `lat`, then print `lon`.

```starter
# your code here
```

```expected
1.6
9.8
```

```tests
assert fix == (1.6, 9.8)
assert lat == 1.6
assert lon == 9.8
```

```solution
fix = (1.6, 9.8)
lat, lon = fix
print(lat)
print(lon)
```

```learn_more
For more information on tuples, see Section 4.2.2 in Lin et al.
(2022), *An Introduction to Python Programming for Scientists and
Engineers.*
```

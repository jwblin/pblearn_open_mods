---
id: intro_pfs_practice.tuples8
type: code
title: Creating a coordinate tuple for a drone's GPS fix
teaches: tuples
requires: lists
---
A drone's GPS fix is recorded as an `(lat, lon)` coordinate pair: `14.2` degrees lat, `1.8` degrees lon. Assign `fix` the tuple `(14.2, 1.8)`. Print `fix`.

```starter
# your code here
```

```expected
(14.2, 1.8)
```

```tests
assert fix == (14.2, 1.8)
```

```solution
fix = (14.2, 1.8)
print(fix)
```

```learn_more
For more information on tuples, see Section 4.2.2 in Lin et al.
(2022), *An Introduction to Python Programming for Scientists and
Engineers.*
```

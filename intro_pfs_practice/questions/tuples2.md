---
id: intro_pfs_practice.tuples2
type: code
title: Creating a coordinate tuple for a drone's GPS fix
teaches: tuples
requires: lists
---
A drone's GPS fix is recorded as an `(lat, lon)` coordinate pair: `18.6` degrees lat, `9.8` degrees lon. Assign `fix` the tuple `(18.6, 9.8)`. Print `fix`.

```starter
# your code here
```

```expected
(18.6, 9.8)
```

```tests
assert fix == (18.6, 9.8)
```

```solution
fix = (18.6, 9.8)
print(fix)
```

```learn_more
For more information on tuples, see Section 4.2.2 in Lin et al.
(2022), *An Introduction to Python Programming for Scientists and
Engineers.*
```

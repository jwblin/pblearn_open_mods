---
id: intro_pfs_practice.tuples10
type: code
title: Unpacking a buoy's drift's tuple into two variables
teaches: tuples
requires: lists
---
A buoy's drift's tuple `(13.4, 12.7)` needs its two coordinates split into separate variables. Assign `drift` this tuple. Using tuple unpacking (not indexing), assign `dx` and `dy` from `drift` in one line. Print `dx`, then print `dy`.

```starter
# your code here
```

```expected
13.4
12.7
```

```tests
assert drift == (13.4, 12.7)
assert dx == 13.4
assert dy == 12.7
```

```solution
drift = (13.4, 12.7)
dx, dy = drift
print(dx)
print(dy)
```

```learn_more
For more information on tuples, see Section 4.2.2 in Lin et al.
(2022), *An Introduction to Python Programming for Scientists and
Engineers.*
```

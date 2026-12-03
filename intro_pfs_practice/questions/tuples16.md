---
id: intro_pfs_practice.tuples16
type: code
title: Unpacking a buoy's drift's tuple into two variables
teaches: tuples
requires: lists
---
A buoy's drift's tuple `(10.9, 13.2)` needs its two coordinates split into separate variables. Assign `drift` this tuple. Using tuple unpacking (not indexing), assign `dx` and `dy` from `drift` in one line. Print `dx`, then print `dy`.

```starter
# your code here
```

```expected
10.9
13.2
```

```tests
assert drift == (10.9, 13.2)
assert dx == 10.9
assert dy == 13.2
```

```solution
drift = (10.9, 13.2)
dx, dy = drift
print(dx)
print(dy)
```

```learn_more
For more information on tuples, see Section 4.2.2 in Lin et al.
(2022), *An Introduction to Python Programming for Scientists and
Engineers.*
```

---
id: intro_pfs_practice.tuples12
type: code
title: Unpacking a well's coordinates's tuple into two variables
teaches: tuples
requires: lists
---
A well's coordinates's tuple `(11.0, 2.1)` needs its two coordinates split into separate variables. Assign `coords` this tuple. Using tuple unpacking (not indexing), assign `east` and `north` from `coords` in one line. Print `east`, then print `north`.

```starter
# your code here
```

```expected
11.0
2.1
```

```tests
assert coords == (11.0, 2.1)
assert east == 11.0
assert north == 2.1
```

```solution
coords = (11.0, 2.1)
east, north = coords
print(east)
print(north)
```

```learn_more
For more information on tuples, see Section 4.2.2 in Lin et al.
(2022), *An Introduction to Python Programming for Scientists and
Engineers.*
```

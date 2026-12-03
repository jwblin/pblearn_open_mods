---
id: intro_pfs_practice.tuples13
type: code
title: Unpacking a sensor's position's tuple into two variables
teaches: tuples
requires: lists
---
A sensor's position's tuple `(4.6, 5.6)` needs its two coordinates split into separate variables. Assign `position` this tuple. Using tuple unpacking (not indexing), assign `x` and `y` from `position` in one line. Print `x`, then print `y`.

```starter
# your code here
```

```expected
4.6
5.6
```

```tests
assert position == (4.6, 5.6)
assert x == 4.6
assert y == 5.6
```

```solution
position = (4.6, 5.6)
x, y = position
print(x)
print(y)
```

```learn_more
For more information on tuples, see Section 4.2.2 in Lin et al.
(2022), *An Introduction to Python Programming for Scientists and
Engineers.*
```

---
id: intro_pfs_practice.tuples11
type: code
title: Unpacking a telescope's pointing's tuple into two variables
teaches: tuples
requires: lists
---
A telescope's pointing's tuple `(4.0, 1.3)` needs its two coordinates split into separate variables. Assign `pointing` this tuple. Using tuple unpacking (not indexing), assign `az` and `el` from `pointing` in one line. Print `az`, then print `el`.

```starter
# your code here
```

```expected
4.0
1.3
```

```tests
assert pointing == (4.0, 1.3)
assert az == 4.0
assert el == 1.3
```

```solution
pointing = (4.0, 1.3)
az, el = pointing
print(az)
print(el)
```

```learn_more
For more information on tuples, see Section 4.2.2 in Lin et al.
(2022), *An Introduction to Python Programming for Scientists and
Engineers.*
```

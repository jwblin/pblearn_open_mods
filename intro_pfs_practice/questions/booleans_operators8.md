---
id: intro_pfs_practice.booleans_operators8
type: code
title: Checking a reservoir level is within its safe operating band
teaches: booleans_operators
requires: booleans
---
A reading of `55.0` is checked against a safe band from `40.0` to `70.0`. Assign `level` the value `55.0`. Using `and`, assign `in_range` the boolean result of whether `level` is at least `40.0` *and* at most `70.0`, then print `in_range`.

```starter
# your code here
```

```expected
True
```

```tests
assert level == 55.0
assert in_range is True
```

```solution
level = 55.0
in_range = level >= 40.0 and level <= 70.0
print(in_range)
```

```learn_more
For more information on boolean operators, see Section 8.2.2 in
Lin et al. (2022), *An Introduction to Python Programming for
Scientists and Engineers.*
```

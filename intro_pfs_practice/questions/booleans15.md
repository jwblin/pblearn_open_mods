---
id: intro_pfs_practice.booleans15
type: code
title: Checking a well's water table against a drought level
teaches: booleans
requires: variables
---
A monitoring well's water table sits at `12.4` m below ground,
checked against a drought threshold of `15.0` m. Assign `depth` the
value `12.4` and `drought_level` the value `15.0`. Using a
comparison operator, assign `in_drought` the boolean result of
whether `depth` is at least `drought_level`, then print
`in_drought`.

```starter
# your code here
```

```expected
False
```

```tests
assert depth == 12.4
assert drought_level == 15.0
assert in_drought is False
```

```solution
depth = 12.4
drought_level = 15.0
in_drought = depth >= drought_level
print(in_drought)
```

```learn_more
For more information on booleans, see Section 8.2.2 in Lin et al.
(2022), *An Introduction to Python Programming for Scientists and
Engineers.*
```

---
id: intro_pfs_practice.booleans2
type: code
title: Checking a power substation's load against a rated maximum
teaches: booleans
requires: variables
---
A power substation's reading is `88.0`, checked against a value of `95.0`. Assign `load` the value `88.0` and `rated_max` the value `95.0`. Using a comparison operator, assign `within_rating` the boolean result of whether `load` is less than `rated_max`, then print `within_rating`.

```starter
# your code here
```

```expected
True
```

```tests
assert load == 88.0
assert rated_max == 95.0
assert within_rating is True
```

```solution
load = 88.0
rated_max = 95.0
within_rating = load < rated_max
print(within_rating)
```

```learn_more
For more information on booleans, see Section 8.2.2 in Lin et al.
(2022), *An Introduction to Python Programming for Scientists and
Engineers.*
```

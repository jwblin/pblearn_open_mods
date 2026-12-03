---
id: intro_pfs_practice.booleans3
type: code
title: Checking a glacier survey's melt rate against a monitoring floor
teaches: booleans
requires: variables
---
A glacier survey's reading is `2.5`, checked against a value of `2.5`. Assign `melt_rate` the value `2.5` and `floor` the value `2.5`. Using a comparison operator, assign `at_floor` the boolean result of whether `melt_rate` equals `floor`, then print `at_floor`.

```starter
# your code here
```

```expected
True
```

```tests
assert melt_rate == 2.5
assert floor == 2.5
assert at_floor is True
```

```solution
melt_rate = 2.5
floor = 2.5
at_floor = melt_rate == floor
print(at_floor)
```

```learn_more
For more information on booleans, see Section 8.2.2 in Lin et al.
(2022), *An Introduction to Python Programming for Scientists and
Engineers.*
```

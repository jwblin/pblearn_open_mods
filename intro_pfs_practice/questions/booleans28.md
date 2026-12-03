---
id: intro_pfs_practice.booleans28
type: code
title: Checking a river gauge's level against a flood stage
teaches: booleans
requires: variables
---
A river gauge's reading is `9.2`, checked against a value of `9.2`. Assign `level` the value `9.2` and `flood_stage` the value `9.2`. Using a comparison operator, assign `at_flood_stage` the boolean result of whether `level` equals `flood_stage`, then print `at_flood_stage`.

```starter
# your code here
```

```expected
True
```

```tests
assert level == 9.2
assert flood_stage == 9.2
assert at_flood_stage is True
```

```solution
level = 9.2
flood_stage = 9.2
at_flood_stage = level == flood_stage
print(at_flood_stage)
```

```learn_more
For more information on booleans, see Section 8.2.2 in Lin et al.
(2022), *An Introduction to Python Programming for Scientists and
Engineers.*
```

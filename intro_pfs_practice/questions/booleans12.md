---
id: intro_pfs_practice.booleans12
type: code
title: Flagging a turbine blade past its vibration limit
teaches: booleans
requires: variables
---
A turbine blade's vibration reading is `4.2` mm/s, checked against
a limit of `3.5` mm/s. Assign `vibration` the value `4.2` and
`limit` the value `3.5`. Using a comparison operator, assign
`over_limit` the boolean result of whether `vibration` exceeds
`limit`, then print `over_limit`.

```starter
# your code here
```

```expected
True
```

```tests
assert vibration == 4.2
assert limit == 3.5
assert over_limit is True
```

```solution
vibration = 4.2
limit = 3.5
over_limit = vibration > limit
print(over_limit)
```

```learn_more
For more information on booleans, see Section 8.2.2 in Lin et al.
(2022), *An Introduction to Python Programming for Scientists and
Engineers.*
```

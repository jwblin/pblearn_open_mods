---
id: intro_pfs_practice.booleans32
type: code
title: Checking a wind tunnel's airspeed against a test ceiling
teaches: booleans
requires: variables
---
A wind tunnel's reading is `340.0`, checked against a value of `340.0`. Assign `airspeed` the value `340.0` and `ceiling` the value `340.0`. Using a comparison operator, assign `off_ceiling` the boolean result of whether `airspeed` is not equal to `ceiling`, then print `off_ceiling`.

```starter
# your code here
```

```expected
False
```

```tests
assert airspeed == 340.0
assert ceiling == 340.0
assert off_ceiling is False
```

```solution
airspeed = 340.0
ceiling = 340.0
off_ceiling = airspeed != ceiling
print(off_ceiling)
```

```learn_more
For more information on booleans, see Section 8.2.2 in Lin et al.
(2022), *An Introduction to Python Programming for Scientists and
Engineers.*
```

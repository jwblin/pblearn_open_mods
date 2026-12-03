---
id: intro_pfs_practice.arithmetic2-14
type: code
title: Counting fish in tanks plus a holding pool
teaches: arithmetic
requires: numeric_types
---

A hatchery has `6` tanks of `30` fish each, plus `9` extra fish in a
holding pool. Assign `tanks` the value `6`, `per_tank` the value
`30`, and `extra` the value `9`. Assign `total_fish` the total
count using one expression, then print `total_fish`.

```starter
# your code here
```

```expected
189
```

```tests
assert tanks == 6
assert per_tank == 30
assert extra == 9
assert total_fish == 189
```

```solution
tanks = 6
per_tank = 30
extra = 9
total_fish = tanks * per_tank + extra
print(total_fish)
```

```learn_more
For more information on arithmetic, see Section 2.2.1 in Lin et
al. (2022), *An Introduction to Python Programming for
Scientists and Engineers.*
```

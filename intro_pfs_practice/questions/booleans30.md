---
id: intro_pfs_practice.booleans30
type: code
title: Checking a satellite's battery temperature against an overheat limit
teaches: booleans
requires: variables
---
A satellite's reading is `55.0`, checked against a value of `60.0`. Assign `battery_temp` the value `55.0` and `overheat_limit` the value `60.0`. Using a comparison operator, assign `within_limit` the boolean result of whether `battery_temp` is less than `overheat_limit`, then print `within_limit`.

```starter
# your code here
```

```expected
True
```

```tests
assert battery_temp == 55.0
assert overheat_limit == 60.0
assert within_limit is True
```

```solution
battery_temp = 55.0
overheat_limit = 60.0
within_limit = battery_temp < overheat_limit
print(within_limit)
```

```learn_more
For more information on booleans, see Section 8.2.2 in Lin et al.
(2022), *An Introduction to Python Programming for Scientists and
Engineers.*
```

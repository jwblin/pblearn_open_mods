---
id: intro_pfs_practice.booleans1
type: code
title: Checking a greenhouse's CO2 level against a ventilation trigger
teaches: booleans
requires: variables
---
A greenhouse's reading is `1200.0`, checked against a value of `1000.0`. Assign `co2_level` the value `1200.0` and `trigger` the value `1000.0`. Using a comparison operator, assign `needs_vent` the boolean result of whether `co2_level` exceeds `trigger`, then print `needs_vent`.

```starter
# your code here
```

```expected
True
```

```tests
assert co2_level == 1200.0
assert trigger == 1000.0
assert needs_vent is True
```

```solution
co2_level = 1200.0
trigger = 1000.0
needs_vent = co2_level > trigger
print(needs_vent)
```

```learn_more
For more information on booleans, see Section 8.2.2 in Lin et al.
(2022), *An Introduction to Python Programming for Scientists and
Engineers.*
```

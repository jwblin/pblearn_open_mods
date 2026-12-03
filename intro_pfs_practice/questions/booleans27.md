---
id: intro_pfs_practice.booleans27
type: code
title: Checking a weather station's rainfall against a flood trigger
teaches: booleans
requires: variables
---
A weather station's reading is `48.0`, checked against a value of `50.0`. Assign `rainfall` the value `48.0` and `flood_trigger` the value `50.0`. Using a comparison operator, assign `flood_warning` the boolean result of whether `rainfall` is at least `flood_trigger`, then print `flood_warning`.

```starter
# your code here
```

```expected
False
```

```tests
assert rainfall == 48.0
assert flood_trigger == 50.0
assert flood_warning is False
```

```solution
rainfall = 48.0
flood_trigger = 50.0
flood_warning = rainfall >= flood_trigger
print(flood_warning)
```

```learn_more
For more information on booleans, see Section 8.2.2 in Lin et al.
(2022), *An Introduction to Python Programming for Scientists and
Engineers.*
```

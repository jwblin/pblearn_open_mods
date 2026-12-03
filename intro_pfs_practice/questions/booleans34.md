---
id: intro_pfs_practice.booleans34
type: code
title: Checking a coral reef site's water temperature against a bleaching line
teaches: booleans
requires: variables
---
A coral reef site's reading is `30.5`, checked against a value of `30.0`. Assign `water_temp` the value `30.5` and `bleaching_line` the value `30.0`. Using a comparison operator, assign `bleaching_risk` the boolean result of whether `water_temp` exceeds `bleaching_line`, then print `bleaching_risk`.

```starter
# your code here
```

```expected
True
```

```tests
assert water_temp == 30.5
assert bleaching_line == 30.0
assert bleaching_risk is True
```

```solution
water_temp = 30.5
bleaching_line = 30.0
bleaching_risk = water_temp > bleaching_line
print(bleaching_risk)
```

```learn_more
For more information on booleans, see Section 8.2.2 in Lin et al.
(2022), *An Introduction to Python Programming for Scientists and
Engineers.*
```

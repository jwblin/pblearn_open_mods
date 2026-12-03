---
id: intro_pfs_practice.booleans6
type: code
title: Checking a telescope dome's wind speed against an operating ceiling
teaches: booleans
requires: variables
---
A telescope dome's reading is `32.0`, checked against a value of `30.0`. Assign `wind_speed` the value `32.0` and `ceiling` the value `30.0`. Using a comparison operator, assign `safe_to_operate` the boolean result of whether `wind_speed` is at most `ceiling`, then print `safe_to_operate`.

```starter
# your code here
```

```expected
False
```

```tests
assert wind_speed == 32.0
assert ceiling == 30.0
assert safe_to_operate is False
```

```solution
wind_speed = 32.0
ceiling = 30.0
safe_to_operate = wind_speed <= ceiling
print(safe_to_operate)
```

```learn_more
For more information on booleans, see Section 8.2.2 in Lin et al.
(2022), *An Introduction to Python Programming for Scientists and
Engineers.*
```

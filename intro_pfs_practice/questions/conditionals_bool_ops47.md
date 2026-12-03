---
id: intro_pfs_practice.conditionals_bool_ops47
type: code
title: Printing a status for a weather station with an if/else
teaches: conditionals_bool_ops
requires: booleans_operators, conditionals
---
A weather station's wind speed reads `174.7` km/h (the limit is `193.5`) and its pressure reads `136.9` hPa (the limit is `117.1`). Assign `wind_speed` the value `174.7` and `pressure` the value `136.9`. Using `if`/`else`, print `ALERT` if either exceeds its own limit (combine with `or`); otherwise print `OK`.

```starter
# your code here
```

```expected
ALERT
```

```tests
assert wind_speed == 174.7
assert pressure == 136.9
```

```solution
wind_speed = 174.7
pressure = 136.9
if wind_speed > 193.5 or pressure > 117.1:
    print("ALERT")
else:
    print("OK")
```

```learn_more
For more information on branching statements, see Section 6.2.4,
and for more information on boolean expressions, see Section 8.2.2,
both in Lin et al. (2022), *An Introduction to Python Programming
for Scientists and Engineers.*
```

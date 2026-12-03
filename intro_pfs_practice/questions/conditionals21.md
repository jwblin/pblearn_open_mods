---
id: intro_pfs_practice.conditionals21
type: code
title: Reporting status against a weather station limit
teaches: conditionals
requires: booleans
---
A weather station's wind speed reads `364.8` km/h. The limit is `367.1` km/h. Assign `wind_speed` the value `364.8`. If `wind_speed` exceeds the limit, print `ALERT`; otherwise print `NORMAL`.

```starter
# your code here
```

```expected
NORMAL
```

```tests
assert wind_speed == 364.8
```

```solution
wind_speed = 364.8
if wind_speed > 367.1:
    print("ALERT")
else:
    print("NORMAL")
```

```learn_more
For more information on branching statements, see Section 6.2.4 in
Lin et al. (2022), *An Introduction to Python Programming for
Scientists and Engineers.*
```

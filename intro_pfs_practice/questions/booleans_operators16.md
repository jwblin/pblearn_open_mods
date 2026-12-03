---
id: intro_pfs_practice.booleans_operators16
type: code
title: Flagging a wind speed that fell outside its operating band
teaches: booleans_operators
requires: booleans
---
A reading of `2.0` is checked against a safe band from `5.0` to `40.0`. Assign `wind_speed` the value `2.0`. Using `or`, assign `out_of_range` the boolean result of whether `wind_speed` is below `5.0` *or* above `40.0`, then print `out_of_range`.

```starter
# your code here
```

```expected
True
```

```tests
assert wind_speed == 2.0
assert out_of_range is True
```

```solution
wind_speed = 2.0
out_of_range = wind_speed < 5.0 or wind_speed > 40.0
print(out_of_range)
```

```learn_more
For more information on boolean operators, see Section 8.2.2 in
Lin et al. (2022), *An Introduction to Python Programming for
Scientists and Engineers.*
```

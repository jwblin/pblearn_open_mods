---
id: intro_pfs_practice.error_handling29
type: code
title: Catching a division error from a zero cross-sectional area
teaches: error_handling
requires: functions_intermed
---
Computing a beam's stress from a force divided by a cross-sectional area should handle the case where the area is
zero without crashing. Assign `force` the value `500` and
`area` the value `0`. Using a `try`/`except` block, attempt to
divide `force` by `area`; if a `ZeroDivisionError` occurs, print
`"area cannot be zero"` instead of letting the program crash.

```starter
force = 500
area = 0
# your code here
```

```expected
area cannot be zero
```

```solution
force = 500
area = 0

try:
    stress = force / area
except ZeroDivisionError:
    print("area cannot be zero")
```

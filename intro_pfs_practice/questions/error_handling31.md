---
id: intro_pfs_practice.error_handling31
type: code
title: Catching a division error from a zero volume
teaches: error_handling
requires: functions_intermed
---
Computing a sample's density from a mass divided by a volume
should handle the case where the volume is zero without
crashing. Assign `mass` the value `40` and `volume` the value
`0`. Using a `try`/`except` block, attempt to divide `mass` by
`volume`; if a `ZeroDivisionError` occurs, print `"volume cannot
be zero"` instead of letting the program crash.

```starter
mass = 40
volume = 0
# your code here
```

```expected
volume cannot be zero
```

```solution
mass = 40
volume = 0

try:
    density = mass / volume
except ZeroDivisionError:
    print("volume cannot be zero")
```

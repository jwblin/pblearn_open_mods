---
id: intro_pfs_practice.error_handling32
type: code
title: Catching a division error from a zero acreage
teaches: error_handling
requires: functions_intermed
---
Computing a farm's yield per acre from a total harvest divided
by its acreage should handle the case where the acreage is zero
without crashing. Assign `harvest` the value `900` and `acres`
the value `0`. Using a `try`/`except` block, attempt to divide
`harvest` by `acres`; if a `ZeroDivisionError` occurs, print
`"acreage cannot be zero"` instead of letting the program
crash.

```starter
harvest = 900
acres = 0
# your code here
```

```expected
acreage cannot be zero
```

```solution
harvest = 900
acres = 0

try:
    yield_per_acre = harvest / acres
except ZeroDivisionError:
    print("acreage cannot be zero")
```

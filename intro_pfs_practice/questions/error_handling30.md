---
id: intro_pfs_practice.error_handling30
type: code
title: Catching a division error from a zero resistance
teaches: error_handling
requires: functions_intermed
---
Computing a circuit's current from a voltage divided by a
resistance should handle the case where the resistance is zero
without crashing. Assign `voltage` the value `12` and
`resistance` the value `0`. Using a `try`/`except` block,
attempt to divide `voltage` by `resistance`; if a
`ZeroDivisionError` occurs, print `"resistance cannot be zero"`
instead of letting the program crash.

```starter
voltage = 12
resistance = 0
# your code here
```

```expected
resistance cannot be zero
```

```solution
voltage = 12
resistance = 0

try:
    current = voltage / resistance
except ZeroDivisionError:
    print("resistance cannot be zero")
```

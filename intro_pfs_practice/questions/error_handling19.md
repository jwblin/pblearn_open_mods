---
id: intro_pfs_practice.error_handling19
type: code
title: Raising a clear error when pressure is negative
teaches: error_handling
requires: functions_intermed
---
A weather station program should refuse a barometric pressure reading that isn't physically possible. Define a function named `validate_pressure` that takes one
parameter, `hpa`: if `hpa` is negative, `raise` a
`ValueError` with the message `"pressure cannot be negative"`; otherwise return
`hpa`. Using a `try`/`except` block, call `validate_pressure(-10)`;
if a `ValueError` is raised, print its message instead of
letting the program crash.

```starter
# your code here
```

```expected
pressure cannot be negative
```

```solution
def validate_pressure(hpa):
    if hpa < 0:
        raise ValueError("pressure cannot be negative")
    return hpa


try:
    validate_pressure(-10)
except ValueError as e:
    print(e)
```

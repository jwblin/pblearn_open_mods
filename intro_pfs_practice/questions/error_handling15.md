---
id: intro_pfs_practice.error_handling15
type: code
title: Raising a clear error when salinity is negative
teaches: error_handling
requires: functions_intermed
---
A seawater-sampling program should refuse a salinity reading that isn't physically possible. Define a function named `validate_salinity` that takes one
parameter, `psu`: if `psu` is negative, `raise` a
`ValueError` with the message `"salinity cannot be negative"`; otherwise return
`psu`. Using a `try`/`except` block, call `validate_salinity(-2)`;
if a `ValueError` is raised, print its message instead of
letting the program crash.

```starter
# your code here
```

```expected
salinity cannot be negative
```

```solution
def validate_salinity(psu):
    if psu < 0:
        raise ValueError("salinity cannot be negative")
    return psu


try:
    validate_salinity(-2)
except ValueError as e:
    print(e)
```

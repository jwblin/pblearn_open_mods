---
id: intro_pfs_practice.error_handling21
type: code
title: Raising a clear error when exposure is negative
teaches: error_handling
requires: functions_intermed
---
An observatory scheduling tool should refuse an exposure time that isn't physically possible. Define a function named `validate_exposure` that takes one
parameter, `seconds`: if `seconds` is negative, `raise` a
`ValueError` with the message `"exposure time cannot be negative"`; otherwise return
`seconds`. Using a `try`/`except` block, call `validate_exposure(-30)`;
if a `ValueError` is raised, print its message instead of
letting the program crash.

```starter
# your code here
```

```expected
exposure time cannot be negative
```

```solution
def validate_exposure(seconds):
    if seconds < 0:
        raise ValueError("exposure time cannot be negative")
    return seconds


try:
    validate_exposure(-30)
except ValueError as e:
    print(e)
```

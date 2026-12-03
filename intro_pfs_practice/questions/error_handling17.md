---
id: intro_pfs_practice.error_handling17
type: code
title: Raising a clear error when dose is negative
teaches: error_handling
requires: functions_intermed
---
A pharmacy dosing tool should refuse a dose that isn't physically possible. Define a function named `validate_dose` that takes one
parameter, `mg`: if `mg` is negative, `raise` a
`ValueError` with the message `"dose cannot be negative"`; otherwise return
`mg`. Using a `try`/`except` block, call `validate_dose(-10)`;
if a `ValueError` is raised, print its message instead of
letting the program crash.

```starter
# your code here
```

```expected
dose cannot be negative
```

```solution
def validate_dose(mg):
    if mg < 0:
        raise ValueError("dose cannot be negative")
    return mg


try:
    validate_dose(-10)
except ValueError as e:
    print(e)
```

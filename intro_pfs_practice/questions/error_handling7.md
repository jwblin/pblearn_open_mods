---
id: intro_pfs_practice.error_handling7
type: code
title: Raising a clear error when resistance is negative
teaches: error_handling
requires: functions_intermed
---
A circuit-testing tool should refuse a resistance value that isn't physically possible. Define a function named `validate_resistance` that takes one
parameter, `ohms`: if `ohms` is negative, `raise` a
`ValueError` with the message `"resistance cannot be negative"`; otherwise return
`ohms`. Using a `try`/`except` block, call `validate_resistance(-15)`;
if a `ValueError` is raised, print its message instead of
letting the program crash.

```starter
# your code here
```

```expected
resistance cannot be negative
```

```solution
def validate_resistance(ohms):
    if ohms < 0:
        raise ValueError("resistance cannot be negative")
    return ohms


try:
    validate_resistance(-15)
except ValueError as e:
    print(e)
```

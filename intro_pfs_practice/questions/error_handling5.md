---
id: intro_pfs_practice.error_handling5
type: code
title: Raising a clear error when discharge is negative
teaches: error_handling
requires: functions_intermed
---
A stream gauge program should refuse a discharge reading that isn't physically possible. Define a function named `validate_discharge` that takes one
parameter, `discharge`: if `discharge` is negative, `raise` a
`ValueError` with the message `"discharge cannot be negative"`; otherwise return
`discharge`. Using a `try`/`except` block, call `validate_discharge(-120)`;
if a `ValueError` is raised, print its message instead of
letting the program crash.

```starter
# your code here
```

```expected
discharge cannot be negative
```

```solution
def validate_discharge(discharge):
    if discharge < 0:
        raise ValueError("discharge cannot be negative")
    return discharge


try:
    validate_discharge(-120)
except ValueError as e:
    print(e)
```

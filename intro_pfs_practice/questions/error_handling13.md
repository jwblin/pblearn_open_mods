---
id: intro_pfs_practice.error_handling13
type: code
title: Raising a clear error when r0 is negative
teaches: error_handling
requires: functions_intermed
---
An epidemic-tracking tool should refuse a reproduction number that isn't physically possible. Define a function named `validate_r0` that takes one
parameter, `r0`: if `r0` is negative, `raise` a
`ValueError` with the message `"reproduction number cannot be negative"`; otherwise return
`r0`. Using a `try`/`except` block, call `validate_r0(-1)`;
if a `ValueError` is raised, print its message instead of
letting the program crash.

```starter
# your code here
```

```expected
reproduction number cannot be negative
```

```solution
def validate_r0(r0):
    if r0 < 0:
        raise ValueError("reproduction number cannot be negative")
    return r0


try:
    validate_r0(-1)
except ValueError as e:
    print(e)
```

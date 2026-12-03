---
id: intro_pfs_practice.error_handling2
type: code
title: Raising a clear error when luminosity is negative
teaches: error_handling
requires: functions_intermed
---
A star catalog entry should refuse a luminosity value that isn't physically possible. Define a function named `validate_luminosity` that takes one
parameter, `luminosity`: if `luminosity` is negative, `raise` a
`ValueError` with the message `"luminosity cannot be negative"`; otherwise return
`luminosity`. Using a `try`/`except` block, call `validate_luminosity(-50)`;
if a `ValueError` is raised, print its message instead of
letting the program crash.

```starter
# your code here
```

```expected
luminosity cannot be negative
```

```solution
def validate_luminosity(luminosity):
    if luminosity < 0:
        raise ValueError("luminosity cannot be negative")
    return luminosity


try:
    validate_luminosity(-50)
except ValueError as e:
    print(e)
```

---
id: intro_pfs_practice.error_handling4
type: code
title: Raising a clear error when intensity is negative
teaches: error_handling
requires: functions_intermed
---
An acoustics tool should refuse a sound intensity value that isn't physically possible. Define a function named `validate_intensity` that takes one
parameter, `intensity`: if `intensity` is negative, `raise` a
`ValueError` with the message `"intensity cannot be negative"`; otherwise return
`intensity`. Using a `try`/`except` block, call `validate_intensity(-3)`;
if a `ValueError` is raised, print its message instead of
letting the program crash.

```starter
# your code here
```

```expected
intensity cannot be negative
```

```solution
def validate_intensity(intensity):
    if intensity < 0:
        raise ValueError("intensity cannot be negative")
    return intensity


try:
    validate_intensity(-3)
except ValueError as e:
    print(e)
```

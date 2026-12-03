---
id: intro_pfs_practice.error_handling16
type: code
title: Raising a clear error when porosity is above 1
teaches: error_handling
requires: functions_intermed
---
A core-sample analysis tool should refuse a porosity value that isn't physically possible. Define a function named `validate_porosity` that takes one
parameter, `fraction`: if `fraction` is above 1, `raise` a
`ValueError` with the message `"porosity cannot exceed 1"`; otherwise return
`fraction`. Using a `try`/`except` block, call `validate_porosity(1.5)`;
if a `ValueError` is raised, print its message instead of
letting the program crash.

```starter
# your code here
```

```expected
porosity cannot exceed 1
```

```solution
def validate_porosity(fraction):
    if fraction > 1:
        raise ValueError("porosity cannot exceed 1")
    return fraction


try:
    validate_porosity(1.5)
except ValueError as e:
    print(e)
```

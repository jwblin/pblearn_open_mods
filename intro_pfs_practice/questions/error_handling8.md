---
id: intro_pfs_practice.error_handling8
type: code
title: Raising a clear error when moisture is negative
teaches: error_handling
requires: functions_intermed
---
A soil-moisture sensor program should refuse a reading that isn't physically possible. Define a function named `validate_moisture` that takes one
parameter, `percent`: if `percent` is negative, `raise` a
`ValueError` with the message `"moisture percentage cannot be negative"`; otherwise return
`percent`. Using a `try`/`except` block, call `validate_moisture(-5)`;
if a `ValueError` is raised, print its message instead of
letting the program crash.

```starter
# your code here
```

```expected
moisture percentage cannot be negative
```

```solution
def validate_moisture(percent):
    if percent < 0:
        raise ValueError("moisture percentage cannot be negative")
    return percent


try:
    validate_moisture(-5)
except ValueError as e:
    print(e)
```

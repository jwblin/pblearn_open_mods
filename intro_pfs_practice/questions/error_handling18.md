---
id: intro_pfs_practice.error_handling18
type: code
title: Raising a clear error when spo2 is above 100
teaches: error_handling
requires: functions_intermed
---
A pulse oximeter program should refuse an oxygen-saturation reading that isn't physically possible. Define a function named `validate_spo2` that takes one
parameter, `percent`: if `percent` is above 100, `raise` a
`ValueError` with the message `"oxygen saturation cannot exceed 100 percent"`; otherwise return
`percent`. Using a `try`/`except` block, call `validate_spo2(105)`;
if a `ValueError` is raised, print its message instead of
letting the program crash.

```starter
# your code here
```

```expected
oxygen saturation cannot exceed 100 percent
```

```solution
def validate_spo2(percent):
    if percent > 100:
        raise ValueError("oxygen saturation cannot exceed 100 percent")
    return percent


try:
    validate_spo2(105)
except ValueError as e:
    print(e)
```

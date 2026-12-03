---
id: intro_pfs_practice.error_handling12
type: code
title: Raising a clear error when temperature is below -273
teaches: error_handling
requires: functions_intermed
---
A furnace controller should refuse a temperature reading that isn't physically possible. Define a function named `validate_temperature` that takes one
parameter, `celsius`: if `celsius` is below -273, `raise` a
`ValueError` with the message `"temperature cannot be below absolute zero"`; otherwise return
`celsius`. Using a `try`/`except` block, call `validate_temperature(-500)`;
if a `ValueError` is raised, print its message instead of
letting the program crash.

```starter
# your code here
```

```expected
temperature cannot be below absolute zero
```

```solution
def validate_temperature(celsius):
    if celsius < -273:
        raise ValueError("temperature cannot be below absolute zero")
    return celsius


try:
    validate_temperature(-500)
except ValueError as e:
    print(e)
```

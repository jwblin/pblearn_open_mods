---
id: intro_pfs_practice.error_handling9
type: code
title: Raising a clear error when charge is above 100
teaches: error_handling
requires: functions_intermed
---
A robot's battery monitor should refuse a charge level that isn't physically possible. Define a function named `validate_charge` that takes one
parameter, `percent`: if `percent` is above 100, `raise` a
`ValueError` with the message `"charge level cannot exceed 100 percent"`; otherwise return
`percent`. Using a `try`/`except` block, call `validate_charge(120)`;
if a `ValueError` is raised, print its message instead of
letting the program crash.

```starter
# your code here
```

```expected
charge level cannot exceed 100 percent
```

```solution
def validate_charge(percent):
    if percent > 100:
        raise ValueError("charge level cannot exceed 100 percent")
    return percent


try:
    validate_charge(120)
except ValueError as e:
    print(e)
```

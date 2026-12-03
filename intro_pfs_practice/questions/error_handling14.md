---
id: intro_pfs_practice.error_handling14
type: code
title: Raising a clear error when slip rate is negative
teaches: error_handling
requires: functions_intermed
---
A fault-monitoring program should refuse a slip-rate reading that isn't physically possible. Define a function named `validate_slip_rate` that takes one
parameter, `mm_per_year`: if `mm_per_year` is negative, `raise` a
`ValueError` with the message `"slip rate cannot be negative"`; otherwise return
`mm_per_year`. Using a `try`/`except` block, call `validate_slip_rate(-3)`;
if a `ValueError` is raised, print its message instead of
letting the program crash.

```starter
# your code here
```

```expected
slip rate cannot be negative
```

```solution
def validate_slip_rate(mm_per_year):
    if mm_per_year < 0:
        raise ValueError("slip rate cannot be negative")
    return mm_per_year


try:
    validate_slip_rate(-3)
except ValueError as e:
    print(e)
```

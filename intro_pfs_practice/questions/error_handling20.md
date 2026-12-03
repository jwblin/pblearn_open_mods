---
id: intro_pfs_practice.error_handling20
type: code
title: Raising a clear error when tension is negative
teaches: error_handling
requires: functions_intermed
---
A cable-rigging tool should refuse a tension reading that isn't physically possible. Define a function named `validate_tension` that takes one
parameter, `newtons`: if `newtons` is negative, `raise` a
`ValueError` with the message `"tension cannot be negative"`; otherwise return
`newtons`. Using a `try`/`except` block, call `validate_tension(-200)`;
if a `ValueError` is raised, print its message instead of
letting the program crash.

```starter
# your code here
```

```expected
tension cannot be negative
```

```solution
def validate_tension(newtons):
    if newtons < 0:
        raise ValueError("tension cannot be negative")
    return newtons


try:
    validate_tension(-200)
except ValueError as e:
    print(e)
```

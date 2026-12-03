---
id: intro_pfs_practice.error_handling23
type: code
title: Raising a clear error when hardness is negative
teaches: error_handling
requires: functions_intermed
---
A hardness-testing tool should refuse a hardness rating that isn't physically possible. Define a function named `validate_hardness` that takes one
parameter, `hv`: if `hv` is negative, `raise` a
`ValueError` with the message `"hardness rating cannot be negative"`; otherwise return
`hv`. Using a `try`/`except` block, call `validate_hardness(-50)`;
if a `ValueError` is raised, print its message instead of
letting the program crash.

```starter
# your code here
```

```expected
hardness rating cannot be negative
```

```solution
def validate_hardness(hv):
    if hv < 0:
        raise ValueError("hardness rating cannot be negative")
    return hv


try:
    validate_hardness(-50)
except ValueError as e:
    print(e)
```

---
id: intro_pfs_practice.input_validation39
type: code
title: Rejecting a stellar parallax that isn't physically possible
teaches: input_validation
requires: error_handling, conditionals
---
A distance-estimation tool should refuse a parallax angle of zero or below, since a star's distance can't be computed without a strictly positive parallax. Define a function named `validate_parallax` that takes one
parameter, `arcsec`: if `arcsec` is at or below 0, `raise` a
`ValueError` with the message `"parallax must be positive"`; otherwise return
`arcsec`. Using a `try`/`except` block, call `validate_parallax(-1)`;
if a `ValueError` is raised, print its message.

```starter
# your code here
```

```expected
parallax must be positive
```

```solution
def validate_parallax(arcsec):
    if arcsec <= 0:
        raise ValueError("parallax must be positive")
    return arcsec


try:
    validate_parallax(-1)
except ValueError as e:
    print(e)
```

---
id: intro_pfs_practice.input_validation24
type: code
title: Rejecting a cabin altitude outside its rated range
teaches: input_validation
requires: error_handling, conditionals, booleans_operators
---
An aircraft's cabin-pressure controller should refuse a cabin-altitude setting that falls outside the system's own rated range. Define a function named `validate_cabin_altitude` that takes one
parameter, `feet`: if `feet` is below `0` or above
`8000`, `raise` a `ValueError` with the message `"cabin altitude out of rated range"`;
otherwise return `feet`. Using a `try`/`except` block,
call `validate_cabin_altitude(10000)`; if a `ValueError` is raised, print its
message.

```starter
# your code here
```

```expected
cabin altitude out of rated range
```

```solution
def validate_cabin_altitude(feet):
    if feet < 0 or feet > 8000:
        raise ValueError("cabin altitude out of rated range")
    return feet


try:
    validate_cabin_altitude(10000)
except ValueError as e:
    print(e)
```

---
id: intro_pfs_practice.input_validation47
type: code
title: Rejecting whichever of two drone readings isn't physically possible
teaches: input_validation
requires: error_handling, conditionals, booleans_operators
---
A drone-telemetry tool should refuse a status report if either its altitude or its battery level isn't a strictly positive value. Define a function named `validate_drone_status` that takes two
parameters, `altitude` and `battery`: if `altitude` is at or below `0`,
`raise` a `ValueError` with the message `"altitude must be positive"`; if `battery`
is at or below `0`, `raise` a `ValueError` with the message
`"battery must be positive"`; otherwise return both as a pair. Using a
`try`/`except` block, call `validate_drone_status(50, -1)`; if a
`ValueError` is raised, print its message.

```starter
# your code here
```

```expected
battery must be positive
```

```solution
def validate_drone_status(altitude, battery):
    if altitude <= 0:
        raise ValueError("altitude must be positive")
    if battery <= 0:
        raise ValueError("battery must be positive")
    return altitude, battery


try:
    validate_drone_status(50, -1)
except ValueError as e:
    print(e)
```

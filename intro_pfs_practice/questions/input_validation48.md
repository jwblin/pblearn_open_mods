---
id: intro_pfs_practice.input_validation48
type: code
title: Rejecting whichever of two engine readings isn't physically possible
teaches: input_validation
requires: error_handling, conditionals, booleans_operators
---
An engine-monitoring tool should refuse a status report if either its RPM or its oil pressure isn't a strictly positive value. Define a function named `validate_engine_status` that takes two
parameters, `rpm` and `oil_pressure`: if `rpm` is at or below `0`,
`raise` a `ValueError` with the message `"rpm must be positive"`; if `oil_pressure`
is at or below `0`, `raise` a `ValueError` with the message
`"oil pressure must be positive"`; otherwise return both as a pair. Using a
`try`/`except` block, call `validate_engine_status(-500, 40)`; if a
`ValueError` is raised, print its message.

```starter
# your code here
```

```expected
rpm must be positive
```

```solution
def validate_engine_status(rpm, oil_pressure):
    if rpm <= 0:
        raise ValueError("rpm must be positive")
    if oil_pressure <= 0:
        raise ValueError("oil pressure must be positive")
    return rpm, oil_pressure


try:
    validate_engine_status(-500, 40)
except ValueError as e:
    print(e)
```

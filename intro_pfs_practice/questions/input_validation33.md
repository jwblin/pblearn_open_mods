---
id: intro_pfs_practice.input_validation33
type: code
title: Rejecting a hydraulic pressure outside its rated range
teaches: input_validation
requires: error_handling, conditionals, booleans_operators
---
A hydraulic-system controller should refuse a pressure reading that falls outside the system's own rated range. Define a function named `validate_hydraulic_pressure` that takes one
parameter, `psi`: if `psi` is below `0` or above
`3000`, `raise` a `ValueError` with the message `"hydraulic pressure out of rated range"`;
otherwise return `psi`. Using a `try`/`except` block,
call `validate_hydraulic_pressure(4000)`; if a `ValueError` is raised, print its
message.

```starter
# your code here
```

```expected
hydraulic pressure out of rated range
```

```solution
def validate_hydraulic_pressure(psi):
    if psi < 0 or psi > 3000:
        raise ValueError("hydraulic pressure out of rated range")
    return psi


try:
    validate_hydraulic_pressure(4000)
except ValueError as e:
    print(e)
```

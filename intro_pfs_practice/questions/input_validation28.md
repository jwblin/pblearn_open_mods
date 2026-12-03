---
id: intro_pfs_practice.input_validation28
type: code
title: Rejecting a laser output power outside its rated range
teaches: input_validation
requires: error_handling, conditionals, booleans_operators
---
A laser-safety tool should refuse an output-power reading that falls outside the device's own rated range. Define a function named `validate_laser_power` that takes one
parameter, `mw`: if `mw` is below `0` or above
`500`, `raise` a `ValueError` with the message `"laser power out of rated range"`;
otherwise return `mw`. Using a `try`/`except` block,
call `validate_laser_power(700)`; if a `ValueError` is raised, print its
message.

```starter
# your code here
```

```expected
laser power out of rated range
```

```solution
def validate_laser_power(mw):
    if mw < 0 or mw > 500:
        raise ValueError("laser power out of rated range")
    return mw


try:
    validate_laser_power(700)
except ValueError as e:
    print(e)
```

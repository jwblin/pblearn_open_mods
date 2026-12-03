---
id: intro_pfs_practice.input_validation14
type: code
title: Rejecting a radiation dose outside anything plausible
teaches: input_validation
requires: error_handling, conditionals, booleans_operators
---
A dosimetry tool should refuse a radiation-dose reading that isn't physically plausible for routine monitoring. Define a function named `validate_dose` that takes one
parameter, `msv`: if `msv` is below `0` or above
`1000`, `raise` a `ValueError` with the message `"radiation dose out of plausible range"`;
otherwise return `msv`. Using a `try`/`except` block,
call `validate_dose(1500)`; if a `ValueError` is raised, print its
message.

```starter
# your code here
```

```expected
radiation dose out of plausible range
```

```solution
def validate_dose(msv):
    if msv < 0 or msv > 1000:
        raise ValueError("radiation dose out of plausible range")
    return msv


try:
    validate_dose(1500)
except ValueError as e:
    print(e)
```

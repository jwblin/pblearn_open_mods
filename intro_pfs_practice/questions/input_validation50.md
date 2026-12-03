---
id: intro_pfs_practice.input_validation50
type: code
title: Rejecting whichever of a patient's two vitals isn't physically possible
teaches: input_validation
requires: error_handling, conditionals, booleans_operators
---
A patient-monitor tool should refuse a vitals report if either the heart rate or the respiration rate isn't a strictly positive value. Define a function named `validate_vitals` that takes two
parameters, `heart_rate` and `resp_rate`: if `heart_rate` is at or below `0`,
`raise` a `ValueError` with the message `"heart rate must be positive"`; if `resp_rate`
is at or below `0`, `raise` a `ValueError` with the message
`"respiration rate must be positive"`; otherwise return both as a pair. Using a
`try`/`except` block, call `validate_vitals(-10, 16)`; if a
`ValueError` is raised, print its message.

```starter
# your code here
```

```expected
heart rate must be positive
```

```solution
def validate_vitals(heart_rate, resp_rate):
    if heart_rate <= 0:
        raise ValueError("heart rate must be positive")
    if resp_rate <= 0:
        raise ValueError("respiration rate must be positive")
    return heart_rate, resp_rate


try:
    validate_vitals(-10, 16)
except ValueError as e:
    print(e)
```

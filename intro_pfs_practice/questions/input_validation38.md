---
id: intro_pfs_practice.input_validation38
type: code
title: Rejecting a half-life that isn't physically possible
teaches: input_validation
requires: error_handling, conditionals
---
A radioactive-decay tool should refuse a half-life value of zero or below, since no real isotope has a half-life that isn't strictly positive. Define a function named `validate_half_life` that takes one
parameter, `years`: if `years` is at or below 0, `raise` a
`ValueError` with the message `"half-life must be positive"`; otherwise return
`years`. Using a `try`/`except` block, call `validate_half_life(0)`;
if a `ValueError` is raised, print its message.

```starter
# your code here
```

```expected
half-life must be positive
```

```solution
def validate_half_life(years):
    if years <= 0:
        raise ValueError("half-life must be positive")
    return years


try:
    validate_half_life(0)
except ValueError as e:
    print(e)
```

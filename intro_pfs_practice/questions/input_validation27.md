---
id: intro_pfs_practice.input_validation27
type: code
title: Rejecting a gear ratio outside its rated range
teaches: input_validation
requires: error_handling, conditionals, booleans_operators
---
A drivetrain-design tool should refuse a gear-ratio value that falls outside the gearbox's own rated range. Define a function named `validate_gear_ratio` that takes one
parameter, `ratio`: if `ratio` is below `0.1` or above
`10`, `raise` a `ValueError` with the message `"gear ratio out of rated range"`;
otherwise return `ratio`. Using a `try`/`except` block,
call `validate_gear_ratio(15)`; if a `ValueError` is raised, print its
message.

```starter
# your code here
```

```expected
gear ratio out of rated range
```

```solution
def validate_gear_ratio(ratio):
    if ratio < 0.1 or ratio > 10:
        raise ValueError("gear ratio out of rated range")
    return ratio


try:
    validate_gear_ratio(15)
except ValueError as e:
    print(e)
```

---
id: intro_pfs_practice.input_validation31
type: code
title: Rejecting a telescope declination outside its only possible range
teaches: input_validation
requires: error_handling, conditionals, booleans_operators
---
An observatory's pointing tool should refuse a declination value that falls outside the only range declination can ever actually take. Define a function named `validate_declination` that takes one
parameter, `degrees`: if `degrees` is below `-90` or above
`90`, `raise` a `ValueError` with the message `"declination must be between -90 and 90"`;
otherwise return `degrees`. Using a `try`/`except` block,
call `validate_declination(100)`; if a `ValueError` is raised, print its
message.

```starter
# your code here
```

```expected
declination must be between -90 and 90
```

```solution
def validate_declination(degrees):
    if degrees < -90 or degrees > 90:
        raise ValueError("declination must be between -90 and 90")
    return degrees


try:
    validate_declination(100)
except ValueError as e:
    print(e)
```

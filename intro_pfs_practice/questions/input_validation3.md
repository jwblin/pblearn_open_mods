---
id: intro_pfs_practice.input_validation3
type: code
title: Rejecting an orbital inclination outside its only possible range
teaches: input_validation
requires: error_handling, conditionals, booleans_operators
---
An orbit-tracking tool should refuse an inclination angle that falls outside the only range inclination can ever actually take. Define a function named `validate_inclination` that takes one
parameter, `degrees`: if `degrees` is below `0` or above
`180`, `raise` a `ValueError` with the message `"inclination must be between 0 and 180"`;
otherwise return `degrees`. Using a `try`/`except` block,
call `validate_inclination(200)`; if a `ValueError` is raised, print its
message.

```starter
# your code here
```

```expected
inclination must be between 0 and 180
```

```solution
def validate_inclination(degrees):
    if degrees < 0 or degrees > 180:
        raise ValueError("inclination must be between 0 and 180")
    return degrees


try:
    validate_inclination(200)
except ValueError as e:
    print(e)
```

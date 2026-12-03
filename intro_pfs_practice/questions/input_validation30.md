---
id: intro_pfs_practice.input_validation30
type: code
title: Rejecting an ambient noise reading outside anything plausible
teaches: input_validation
requires: error_handling, conditionals, booleans_operators
---
A workplace-safety tool should refuse an ambient-noise reading that isn't physically plausible. Define a function named `validate_noise` that takes one
parameter, `db`: if `db` is below `0` or above
`120`, `raise` a `ValueError` with the message `"noise level out of plausible range"`;
otherwise return `db`. Using a `try`/`except` block,
call `validate_noise(150)`; if a `ValueError` is raised, print its
message.

```starter
# your code here
```

```expected
noise level out of plausible range
```

```solution
def validate_noise(db):
    if db < 0 or db > 120:
        raise ValueError("noise level out of plausible range")
    return db


try:
    validate_noise(150)
except ValueError as e:
    print(e)
```

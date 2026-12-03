---
id: intro_pfs_practice.input_validation16
type: code
title: Rejecting a sound pressure level outside anything plausible
teaches: input_validation
requires: error_handling, conditionals, booleans_operators
---
An acoustics tool should refuse a sound-pressure-level reading that isn't physically plausible. Define a function named `validate_spl` that takes one
parameter, `db`: if `db` is below `0` or above
`140`, `raise` a `ValueError` with the message `"sound pressure level out of plausible range"`;
otherwise return `db`. Using a `try`/`except` block,
call `validate_spl(180)`; if a `ValueError` is raised, print its
message.

```starter
# your code here
```

```expected
sound pressure level out of plausible range
```

```solution
def validate_spl(db):
    if db < 0 or db > 140:
        raise ValueError("sound pressure level out of plausible range")
    return db


try:
    validate_spl(180)
except ValueError as e:
    print(e)
```

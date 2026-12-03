---
id: intro_pfs_practice.input_validation6
type: code
title: Rejecting an intraocular pressure outside anything plausible
teaches: input_validation
requires: error_handling, conditionals, booleans_operators
---
An eye clinic's tool should refuse an intraocular-pressure reading that isn't physically plausible. Define a function named `validate_iop` that takes one
parameter, `mmhg`: if `mmhg` is below `5` or above
`45`, `raise` a `ValueError` with the message `"intraocular pressure out of plausible range"`;
otherwise return `mmhg`. Using a `try`/`except` block,
call `validate_iop(60)`; if a `ValueError` is raised, print its
message.

```starter
# your code here
```

```expected
intraocular pressure out of plausible range
```

```solution
def validate_iop(mmhg):
    if mmhg < 5 or mmhg > 45:
        raise ValueError("intraocular pressure out of plausible range")
    return mmhg


try:
    validate_iop(60)
except ValueError as e:
    print(e)
```

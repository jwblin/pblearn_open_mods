---
id: intro_pfs_practice.input_validation23
type: code
title: Rejecting a systolic blood pressure outside anything plausible
teaches: input_validation
requires: error_handling, conditionals, booleans_operators
---
A patient monitor should refuse a systolic blood-pressure reading that isn't physically plausible for a living person. Define a function named `validate_systolic` that takes one
parameter, `mmhg`: if `mmhg` is below `70` or above
`200`, `raise` a `ValueError` with the message `"systolic pressure out of plausible range"`;
otherwise return `mmhg`. Using a `try`/`except` block,
call `validate_systolic(250)`; if a `ValueError` is raised, print its
message.

```starter
# your code here
```

```expected
systolic pressure out of plausible range
```

```solution
def validate_systolic(mmhg):
    if mmhg < 70 or mmhg > 200:
        raise ValueError("systolic pressure out of plausible range")
    return mmhg


try:
    validate_systolic(250)
except ValueError as e:
    print(e)
```

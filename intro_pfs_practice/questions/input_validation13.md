---
id: intro_pfs_practice.input_validation13
type: code
title: Rejecting a brix reading outside anything plausible
teaches: input_validation
requires: error_handling, conditionals, booleans_operators
---
A winery's refractometer tool should refuse a brix (sugar content) reading that isn't physically plausible. Define a function named `validate_brix` that takes one
parameter, `percent`: if `percent` is below `0` or above
`32`, `raise` a `ValueError` with the message `"brix reading out of plausible range"`;
otherwise return `percent`. Using a `try`/`except` block,
call `validate_brix(45)`; if a `ValueError` is raised, print its
message.

```starter
# your code here
```

```expected
brix reading out of plausible range
```

```solution
def validate_brix(percent):
    if percent < 0 or percent > 32:
        raise ValueError("brix reading out of plausible range")
    return percent


try:
    validate_brix(45)
except ValueError as e:
    print(e)
```

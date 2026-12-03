---
id: intro_pfs_practice.input_validation4
type: code
title: Rejecting an ozone reading outside anything plausible
teaches: input_validation
requires: error_handling, conditionals, booleans_operators
---
An air-quality monitor should refuse an ozone-concentration reading that isn't physically plausible. Define a function named `validate_ozone` that takes one
parameter, `ppb`: if `ppb` is below `0` or above
`500`, `raise` a `ValueError` with the message `"ozone concentration out of plausible range"`;
otherwise return `ppb`. Using a `try`/`except` block,
call `validate_ozone(600)`; if a `ValueError` is raised, print its
message.

```starter
# your code here
```

```expected
ozone concentration out of plausible range
```

```solution
def validate_ozone(ppb):
    if ppb < 0 or ppb > 500:
        raise ValueError("ozone concentration out of plausible range")
    return ppb


try:
    validate_ozone(600)
except ValueError as e:
    print(e)
```

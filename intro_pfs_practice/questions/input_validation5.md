---
id: intro_pfs_practice.input_validation5
type: code
title: Rejecting a rock density outside anything plausible
teaches: input_validation
requires: error_handling, conditionals, booleans_operators
---
A geology lab should refuse a rock-sample density reading that isn't physically plausible. Define a function named `validate_density` that takes one
parameter, `g_cm3`: if `g_cm3` is below `1` or above
`10`, `raise` a `ValueError` with the message `"density out of plausible range"`;
otherwise return `g_cm3`. Using a `try`/`except` block,
call `validate_density(15)`; if a `ValueError` is raised, print its
message.

```starter
# your code here
```

```expected
density out of plausible range
```

```solution
def validate_density(g_cm3):
    if g_cm3 < 1 or g_cm3 > 10:
        raise ValueError("density out of plausible range")
    return g_cm3


try:
    validate_density(15)
except ValueError as e:
    print(e)
```

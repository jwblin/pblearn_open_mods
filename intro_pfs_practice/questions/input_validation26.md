---
id: intro_pfs_practice.input_validation26
type: code
title: Rejecting a soil nitrogen reading outside anything plausible
teaches: input_validation
requires: error_handling, conditionals, booleans_operators
---
A soil-testing lab should refuse a nitrogen-content reading that isn't physically plausible. Define a function named `validate_nitrogen` that takes one
parameter, `percent`: if `percent` is below `0` or above
`10`, `raise` a `ValueError` with the message `"nitrogen content out of plausible range"`;
otherwise return `percent`. Using a `try`/`except` block,
call `validate_nitrogen(15)`; if a `ValueError` is raised, print its
message.

```starter
# your code here
```

```expected
nitrogen content out of plausible range
```

```solution
def validate_nitrogen(percent):
    if percent < 0 or percent > 10:
        raise ValueError("nitrogen content out of plausible range")
    return percent


try:
    validate_nitrogen(15)
except ValueError as e:
    print(e)
```

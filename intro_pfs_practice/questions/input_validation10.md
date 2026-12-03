---
id: intro_pfs_practice.input_validation10
type: code
title: Rejecting a tensile strain outside anything plausible
teaches: input_validation
requires: error_handling, conditionals, booleans_operators
---
A materials-testing rig should refuse a tensile-strain reading that isn't physically plausible. Define a function named `validate_strain` that takes one
parameter, `percent`: if `percent` is below `0` or above
`50`, `raise` a `ValueError` with the message `"strain out of plausible range"`;
otherwise return `percent`. Using a `try`/`except` block,
call `validate_strain(80)`; if a `ValueError` is raised, print its
message.

```starter
# your code here
```

```expected
strain out of plausible range
```

```solution
def validate_strain(percent):
    if percent < 0 or percent > 50:
        raise ValueError("strain out of plausible range")
    return percent


try:
    validate_strain(80)
except ValueError as e:
    print(e)
```

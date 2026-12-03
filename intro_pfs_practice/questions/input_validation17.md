---
id: intro_pfs_practice.input_validation17
type: code
title: Rejecting a turbidity reading outside anything plausible
teaches: input_validation
requires: error_handling, conditionals, booleans_operators
---
A river-monitoring tool should refuse a turbidity reading that isn't physically plausible. Define a function named `validate_turbidity` that takes one
parameter, `ntu`: if `ntu` is below `0` or above
`4000`, `raise` a `ValueError` with the message `"turbidity out of plausible range"`;
otherwise return `ntu`. Using a `try`/`except` block,
call `validate_turbidity(5000)`; if a `ValueError` is raised, print its
message.

```starter
# your code here
```

```expected
turbidity out of plausible range
```

```solution
def validate_turbidity(ntu):
    if ntu < 0 or ntu > 4000:
        raise ValueError("turbidity out of plausible range")
    return ntu


try:
    validate_turbidity(5000)
except ValueError as e:
    print(e)
```

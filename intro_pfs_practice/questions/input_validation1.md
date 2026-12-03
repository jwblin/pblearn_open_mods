---
id: intro_pfs_practice.input_validation1
type: code
title: Rejecting a blood glucose reading outside anything plausible
teaches: input_validation
requires: error_handling, conditionals, booleans_operators
---
A glucose monitor should refuse a blood glucose reading that isn't physically plausible. Define a function named `validate_glucose` that takes one
parameter, `mg_dl`: if `mg_dl` is below `20` or above
`600`, `raise` a `ValueError` with the message `"blood glucose out of plausible range"`;
otherwise return `mg_dl`. Using a `try`/`except` block,
call `validate_glucose(700)`; if a `ValueError` is raised, print its
message.

```starter
# your code here
```

```expected
blood glucose out of plausible range
```

```solution
def validate_glucose(mg_dl):
    if mg_dl < 20 or mg_dl > 600:
        raise ValueError("blood glucose out of plausible range")
    return mg_dl


try:
    validate_glucose(700)
except ValueError as e:
    print(e)
```

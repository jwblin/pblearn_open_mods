---
id: intro_pfs_practice.input_validation43
type: code
title: Rejecting a sensor sampling rate that isn't physically possible
teaches: input_validation
requires: error_handling, conditionals
---
A data-logging tool should refuse a sampling-rate setting of zero or below, since a sensor can't sample at a rate that isn't strictly positive. Define a function named `validate_sampling_rate` that takes one
parameter, `hz`: if `hz` is at or below 0, `raise` a
`ValueError` with the message `"sampling rate must be positive"`; otherwise return
`hz`. Using a `try`/`except` block, call `validate_sampling_rate(0)`;
if a `ValueError` is raised, print its message.

```starter
# your code here
```

```expected
sampling rate must be positive
```

```solution
def validate_sampling_rate(hz):
    if hz <= 0:
        raise ValueError("sampling rate must be positive")
    return hz


try:
    validate_sampling_rate(0)
except ValueError as e:
    print(e)
```

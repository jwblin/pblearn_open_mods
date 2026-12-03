---
id: intro_pfs_practice.input_validation41
type: code
title: Rejecting a reservoir level that exceeds the spillway height
teaches: input_validation
requires: error_handling, conditionals
---
A dam-monitoring tool should refuse a reservoir-level reading that exceeds the spillway's own height, since water can't actually sit above that level. Define a function named `validate_reservoir_level` that takes one
parameter, `meters`: if `meters` is above 100, `raise` a
`ValueError` with the message `"reservoir level exceeds spillway height"`; otherwise return
`meters`. Using a `try`/`except` block, call `validate_reservoir_level(120)`;
if a `ValueError` is raised, print its message.

```starter
# your code here
```

```expected
reservoir level exceeds spillway height
```

```solution
def validate_reservoir_level(meters):
    if meters > 100:
        raise ValueError("reservoir level exceeds spillway height")
    return meters


try:
    validate_reservoir_level(120)
except ValueError as e:
    print(e)
```

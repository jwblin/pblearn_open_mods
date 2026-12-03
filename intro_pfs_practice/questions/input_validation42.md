---
id: intro_pfs_practice.input_validation42
type: code
title: Rejecting a pump flow rate that isn't physically possible
teaches: input_validation
requires: error_handling, conditionals
---
A pump-monitoring tool should refuse a flow-rate reading of zero or below, since no real pump delivers a flow that isn't strictly positive. Define a function named `validate_flow_rate` that takes one
parameter, `lpm`: if `lpm` is at or below 0, `raise` a
`ValueError` with the message `"flow rate must be positive"`; otherwise return
`lpm`. Using a `try`/`except` block, call `validate_flow_rate(-10)`;
if a `ValueError` is raised, print its message.

```starter
# your code here
```

```expected
flow rate must be positive
```

```solution
def validate_flow_rate(lpm):
    if lpm <= 0:
        raise ValueError("flow rate must be positive")
    return lpm


try:
    validate_flow_rate(-10)
except ValueError as e:
    print(e)
```

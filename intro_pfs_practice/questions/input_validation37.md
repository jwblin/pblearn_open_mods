---
id: intro_pfs_practice.input_validation37
type: code
title: Rejecting a reaction rate constant that isn't physically possible
teaches: input_validation
requires: error_handling, conditionals
---
A chemistry simulation should refuse a reaction rate constant of zero or below, since no real reaction proceeds at a rate that isn't strictly positive. Define a function named `validate_rate_constant` that takes one
parameter, `k`: if `k` is at or below 0, `raise` a
`ValueError` with the message `"rate constant must be positive"`; otherwise return
`k`. Using a `try`/`except` block, call `validate_rate_constant(-2)`;
if a `ValueError` is raised, print its message.

```starter
# your code here
```

```expected
rate constant must be positive
```

```solution
def validate_rate_constant(k):
    if k <= 0:
        raise ValueError("rate constant must be positive")
    return k


try:
    validate_rate_constant(-2)
except ValueError as e:
    print(e)
```

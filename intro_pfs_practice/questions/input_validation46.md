---
id: intro_pfs_practice.input_validation46
type: code
title: Rejecting whichever dimension of a shipping crate is non-positive
teaches: input_validation
requires: error_handling, conditionals, booleans_operators
---
A logistics tool should refuse a crate description if either its length or its width isn't a strictly positive measurement. Define a function named `validate_crate` that takes two
parameters, `length` and `width`: if `length` is at or below `0`,
`raise` a `ValueError` with the message `"length must be positive"`; if `width`
is at or below `0`, `raise` a `ValueError` with the message
`"width must be positive"`; otherwise return both as a pair. Using a
`try`/`except` block, call `validate_crate(-2, 8)`; if a
`ValueError` is raised, print its message.

```starter
# your code here
```

```expected
length must be positive
```

```solution
def validate_crate(length, width):
    if length <= 0:
        raise ValueError("length must be positive")
    if width <= 0:
        raise ValueError("width must be positive")
    return length, width


try:
    validate_crate(-2, 8)
except ValueError as e:
    print(e)
```

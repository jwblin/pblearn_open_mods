---
id: intro_pfs_practice.input_validation44
type: code
title: Rejecting whichever side of a rectangular plot is non-positive
teaches: input_validation
requires: error_handling, conditionals, booleans_operators
---
A land-survey tool should refuse a plot description if either its width or its height isn't a strictly positive length. Define a function named `validate_plot` that takes two
parameters, `width` and `height`: if `width` is at or below `0`,
`raise` a `ValueError` with the message `"width must be positive"`; if `height`
is at or below `0`, `raise` a `ValueError` with the message
`"height must be positive"`; otherwise return both as a pair. Using a
`try`/`except` block, call `validate_plot(-5, 10)`; if a
`ValueError` is raised, print its message.

```starter
# your code here
```

```expected
width must be positive
```

```solution
def validate_plot(width, height):
    if width <= 0:
        raise ValueError("width must be positive")
    if height <= 0:
        raise ValueError("height must be positive")
    return width, height


try:
    validate_plot(-5, 10)
except ValueError as e:
    print(e)
```

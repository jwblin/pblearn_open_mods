---
id: intro_pfs_practice.input_validation49
type: code
title: Rejecting whichever of two mixing-tank readings isn't physically possible
teaches: input_validation
requires: error_handling, conditionals, booleans_operators
---
A process-control tool should refuse a tank status report if either its fill level or its stirring speed isn't a strictly positive value. Define a function named `validate_tank_status` that takes two
parameters, `fill_level` and `stir_speed`: if `fill_level` is at or below `0`,
`raise` a `ValueError` with the message `"fill level must be positive"`; if `stir_speed`
is at or below `0`, `raise` a `ValueError` with the message
`"stir speed must be positive"`; otherwise return both as a pair. Using a
`try`/`except` block, call `validate_tank_status(60, -20)`; if a
`ValueError` is raised, print its message.

```starter
# your code here
```

```expected
stir speed must be positive
```

```solution
def validate_tank_status(fill_level, stir_speed):
    if fill_level <= 0:
        raise ValueError("fill level must be positive")
    if stir_speed <= 0:
        raise ValueError("stir speed must be positive")
    return fill_level, stir_speed


try:
    validate_tank_status(60, -20)
except ValueError as e:
    print(e)
```

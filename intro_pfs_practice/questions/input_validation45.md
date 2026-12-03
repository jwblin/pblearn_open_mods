---
id: intro_pfs_practice.input_validation45
type: code
title: Rejecting whichever reagent volume in a mixture is non-positive
teaches: input_validation
requires: error_handling, conditionals, booleans_operators
---
A chemistry mixing tool should refuse a two-reagent recipe if either reagent's volume isn't a strictly positive amount. Define a function named `mix_reagents` that takes two
parameters, `volume_a` and `volume_b`: if `volume_a` is at or below `0`,
`raise` a `ValueError` with the message `"volume_a must be positive"`; if `volume_b`
is at or below `0`, `raise` a `ValueError` with the message
`"volume_b must be positive"`; otherwise return both as a pair. Using a
`try`/`except` block, call `mix_reagents(15, -3)`; if a
`ValueError` is raised, print its message.

```starter
# your code here
```

```expected
volume_b must be positive
```

```solution
def mix_reagents(volume_a, volume_b):
    if volume_a <= 0:
        raise ValueError("volume_a must be positive")
    if volume_b <= 0:
        raise ValueError("volume_b must be positive")
    return volume_a, volume_b


try:
    mix_reagents(15, -3)
except ValueError as e:
    print(e)
```

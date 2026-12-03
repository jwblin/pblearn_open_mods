---
id: intro_pfs_practice.input_validation25
type: code
title: Rejecting a chlorine residual outside its only sensible range
teaches: input_validation
requires: error_handling, conditionals, booleans_operators
---
A water-treatment tool should refuse a chlorine-residual reading that falls outside the range a treated supply should ever actually show. Define a function named `validate_chlorine` that takes one
parameter, `mg_l`: if `mg_l` is below `0` or above
`5`, `raise` a `ValueError` with the message `"chlorine residual out of sensible range"`;
otherwise return `mg_l`. Using a `try`/`except` block,
call `validate_chlorine(8)`; if a `ValueError` is raised, print its
message.

```starter
# your code here
```

```expected
chlorine residual out of sensible range
```

```solution
def validate_chlorine(mg_l):
    if mg_l < 0 or mg_l > 5:
        raise ValueError("chlorine residual out of sensible range")
    return mg_l


try:
    validate_chlorine(8)
except ValueError as e:
    print(e)
```

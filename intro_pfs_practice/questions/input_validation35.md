---
id: intro_pfs_practice.input_validation35
type: code
title: Rejecting a fermentation tank pH outside its only sensible range
teaches: input_validation
requires: error_handling, conditionals, booleans_operators
---
A brewery's fermentation-monitoring tool should refuse a pH reading that falls outside the range a healthy fermentation should ever actually show. Define a function named `validate_ferment_ph` that takes one
parameter, `ph`: if `ph` is below `3` or above
`9`, `raise` a `ValueError` with the message `"fermentation pH out of sensible range"`;
otherwise return `ph`. Using a `try`/`except` block,
call `validate_ferment_ph(12)`; if a `ValueError` is raised, print its
message.

```starter
# your code here
```

```expected
fermentation pH out of sensible range
```

```solution
def validate_ferment_ph(ph):
    if ph < 3 or ph > 9:
        raise ValueError("fermentation pH out of sensible range")
    return ph


try:
    validate_ferment_ph(12)
except ValueError as e:
    print(e)
```

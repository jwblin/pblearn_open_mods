---
id: intro_pfs_practice.input_validation8
type: code
title: Rejecting a lab magnet's field strength outside its rated range
teaches: input_validation
requires: error_handling, conditionals, booleans_operators
---
A physics lab should refuse a magnetic-field-strength reading that falls outside the magnet's own rated range. Define a function named `validate_field_strength` that takes one
parameter, `tesla`: if `tesla` is below `0` or above
`10`, `raise` a `ValueError` with the message `"field strength out of rated range"`;
otherwise return `tesla`. Using a `try`/`except` block,
call `validate_field_strength(25)`; if a `ValueError` is raised, print its
message.

```starter
# your code here
```

```expected
field strength out of rated range
```

```solution
def validate_field_strength(tesla):
    if tesla < 0 or tesla > 10:
        raise ValueError("field strength out of rated range")
    return tesla


try:
    validate_field_strength(25)
except ValueError as e:
    print(e)
```

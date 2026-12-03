---
id: intro_pfs_practice.input_validation15
type: code
title: Rejecting a kiln firing temperature outside its rated range
teaches: input_validation
requires: error_handling, conditionals, booleans_operators
---
A ceramics kiln's controller should refuse a firing-temperature setting that falls outside the kiln's own rated range. Define a function named `validate_kiln_temp` that takes one
parameter, `celsius`: if `celsius` is below `600` or above
`1300`, `raise` a `ValueError` with the message `"firing temperature out of rated range"`;
otherwise return `celsius`. Using a `try`/`except` block,
call `validate_kiln_temp(2000)`; if a `ValueError` is raised, print its
message.

```starter
# your code here
```

```expected
firing temperature out of rated range
```

```solution
def validate_kiln_temp(celsius):
    if celsius < 600 or celsius > 1300:
        raise ValueError("firing temperature out of rated range")
    return celsius


try:
    validate_kiln_temp(2000)
except ValueError as e:
    print(e)
```

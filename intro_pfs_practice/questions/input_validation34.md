---
id: intro_pfs_practice.input_validation34
type: code
title: Rejecting a battery cell temperature outside its rated range
teaches: input_validation
requires: error_handling, conditionals, booleans_operators
---
A battery-management tool should refuse a cell-temperature reading that falls outside the cell's own rated range. Define a function named `validate_cell_temp` that takes one
parameter, `celsius`: if `celsius` is below `-20` or above
`60`, `raise` a `ValueError` with the message `"cell temperature out of rated range"`;
otherwise return `celsius`. Using a `try`/`except` block,
call `validate_cell_temp(80)`; if a `ValueError` is raised, print its
message.

```starter
# your code here
```

```expected
cell temperature out of rated range
```

```solution
def validate_cell_temp(celsius):
    if celsius < -20 or celsius > 60:
        raise ValueError("cell temperature out of rated range")
    return celsius


try:
    validate_cell_temp(80)
except ValueError as e:
    print(e)
```

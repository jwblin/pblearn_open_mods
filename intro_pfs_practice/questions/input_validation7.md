---
id: intro_pfs_practice.input_validation7
type: code
title: Rejecting a battery cell voltage outside its rated range
teaches: input_validation
requires: error_handling, conditionals, booleans_operators
---
A battery-test rig should refuse a cell-voltage reading that falls outside the cell's own rated range. Define a function named `validate_cell_voltage` that takes one
parameter, `volts`: if `volts` is below `0` or above
`5`, `raise` a `ValueError` with the message `"cell voltage out of rated range"`;
otherwise return `volts`. Using a `try`/`except` block,
call `validate_cell_voltage(9)`; if a `ValueError` is raised, print its
message.

```starter
# your code here
```

```expected
cell voltage out of rated range
```

```solution
def validate_cell_voltage(volts):
    if volts < 0 or volts > 5:
        raise ValueError("cell voltage out of rated range")
    return volts


try:
    validate_cell_voltage(9)
except ValueError as e:
    print(e)
```

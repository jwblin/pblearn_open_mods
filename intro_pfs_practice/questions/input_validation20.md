---
id: intro_pfs_practice.input_validation20
type: code
title: Rejecting a greenhouse CO2 reading outside its rated range
teaches: input_validation
requires: error_handling, conditionals, booleans_operators
---
A greenhouse controller should refuse a CO2 reading that falls outside the range its sensor is rated to measure. Define a function named `validate_co2` that takes one
parameter, `ppm`: if `ppm` is below `300` or above
`2000`, `raise` a `ValueError` with the message `"CO2 reading out of rated range"`;
otherwise return `ppm`. Using a `try`/`except` block,
call `validate_co2(2500)`; if a `ValueError` is raised, print its
message.

```starter
# your code here
```

```expected
CO2 reading out of rated range
```

```solution
def validate_co2(ppm):
    if ppm < 300 or ppm > 2000:
        raise ValueError("CO2 reading out of rated range")
    return ppm


try:
    validate_co2(2500)
except ValueError as e:
    print(e)
```

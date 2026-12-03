---
id: intro_pfs_practice.input_validation32
type: code
title: Rejecting a soil salinity reading outside anything plausible
teaches: input_validation
requires: error_handling, conditionals, booleans_operators
---
An irrigation tool should refuse a soil-salinity reading that isn't physically plausible. Define a function named `validate_soil_salinity` that takes one
parameter, `ds_m`: if `ds_m` is below `0` or above
`16`, `raise` a `ValueError` with the message `"soil salinity out of plausible range"`;
otherwise return `ds_m`. Using a `try`/`except` block,
call `validate_soil_salinity(20)`; if a `ValueError` is raised, print its
message.

```starter
# your code here
```

```expected
soil salinity out of plausible range
```

```solution
def validate_soil_salinity(ds_m):
    if ds_m < 0 or ds_m > 16:
        raise ValueError("soil salinity out of plausible range")
    return ds_m


try:
    validate_soil_salinity(20)
except ValueError as e:
    print(e)
```

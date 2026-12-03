---
id: intro_pfs_practice.input_validation12
type: code
title: Rejecting a wind-chill reading outside anything plausible
teaches: input_validation
requires: error_handling, conditionals, booleans_operators
---
A weather station should refuse a wind-chill reading that isn't physically plausible. Define a function named `validate_wind_chill` that takes one
parameter, `celsius`: if `celsius` is below `-60` or above
`50`, `raise` a `ValueError` with the message `"wind chill out of plausible range"`;
otherwise return `celsius`. Using a `try`/`except` block,
call `validate_wind_chill(-80)`; if a `ValueError` is raised, print its
message.

```starter
# your code here
```

```expected
wind chill out of plausible range
```

```solution
def validate_wind_chill(celsius):
    if celsius < -60 or celsius > 50:
        raise ValueError("wind chill out of plausible range")
    return celsius


try:
    validate_wind_chill(-80)
except ValueError as e:
    print(e)
```

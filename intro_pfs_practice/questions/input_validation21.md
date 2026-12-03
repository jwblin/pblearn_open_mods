---
id: intro_pfs_practice.input_validation21
type: code
title: Rejecting a seismic station elevation outside anything plausible
teaches: input_validation
requires: error_handling, conditionals, booleans_operators
---
A seismic-network tool should refuse a station-elevation reading that isn't physically plausible. Define a function named `validate_station_elevation` that takes one
parameter, `meters`: if `meters` is below `0` or above
`5000`, `raise` a `ValueError` with the message `"station elevation out of plausible range"`;
otherwise return `meters`. Using a `try`/`except` block,
call `validate_station_elevation(6000)`; if a `ValueError` is raised, print its
message.

```starter
# your code here
```

```expected
station elevation out of plausible range
```

```solution
def validate_station_elevation(meters):
    if meters < 0 or meters > 5000:
        raise ValueError("station elevation out of plausible range")
    return meters


try:
    validate_station_elevation(6000)
except ValueError as e:
    print(e)
```

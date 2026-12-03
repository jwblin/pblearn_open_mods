---
id: intro_pfs_practice.error_handling10
type: code
title: Raising a clear error when pollutant is negative
teaches: error_handling
requires: functions_intermed
---
An air-quality program should refuse a pollutant concentration that isn't physically possible. Define a function named `validate_pollutant` that takes one
parameter, `ppm`: if `ppm` is negative, `raise` a
`ValueError` with the message `"pollutant concentration cannot be negative"`; otherwise return
`ppm`. Using a `try`/`except` block, call `validate_pollutant(-4)`;
if a `ValueError` is raised, print its message instead of
letting the program crash.

```starter
# your code here
```

```expected
pollutant concentration cannot be negative
```

```solution
def validate_pollutant(ppm):
    if ppm < 0:
        raise ValueError("pollutant concentration cannot be negative")
    return ppm


try:
    validate_pollutant(-4)
except ValueError as e:
    print(e)
```

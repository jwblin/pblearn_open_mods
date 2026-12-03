---
id: intro_pfs_practice.error_handling11
type: code
title: Raising a clear error when airspeed is negative
teaches: error_handling
requires: functions_intermed
---
A flight-data recorder should refuse an airspeed reading that isn't physically possible. Define a function named `validate_airspeed` that takes one
parameter, `knots`: if `knots` is negative, `raise` a
`ValueError` with the message `"airspeed cannot be negative"`; otherwise return
`knots`. Using a `try`/`except` block, call `validate_airspeed(-50)`;
if a `ValueError` is raised, print its message instead of
letting the program crash.

```starter
# your code here
```

```expected
airspeed cannot be negative
```

```solution
def validate_airspeed(knots):
    if knots < 0:
        raise ValueError("airspeed cannot be negative")
    return knots


try:
    validate_airspeed(-50)
except ValueError as e:
    print(e)
```

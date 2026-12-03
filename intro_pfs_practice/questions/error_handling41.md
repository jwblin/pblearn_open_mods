---
id: intro_pfs_practice.error_handling41
type: code
title: Catching two different error types from a missing sensor value
teaches: error_handling
requires: functions_intermed, type_conversion
---
A robot's sensor-fusion routine can fail with more than one
error type depending on what a missing sensor value looks
like, and both should be treated the exact same way -- naming
them together in a single `except` clause as a tuple, `except
(TypeError, ValueError):`, rather than writing two separate
clauses. Assign `sensor_value` the value `None`. Using a
`try`/`except` block, attempt to convert `sensor_value` to a
`float`; catch both `TypeError` and `ValueError` together in
one clause, printing `"cannot process sensor value"` if either
occurs.

```starter
sensor_value = None
# your code here
```

```expected
cannot process sensor value
```

```solution
sensor_value = None

try:
    value = float(sensor_value)
except (TypeError, ValueError):
    print("cannot process sensor value")
```

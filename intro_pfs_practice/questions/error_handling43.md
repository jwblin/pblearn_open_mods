---
id: intro_pfs_practice.error_handling43
type: code
title: Catching two different error types from a missing altitude
teaches: error_handling
requires: functions_intermed, type_conversion
---
A flight-data pipeline can fail with more than one error type
depending on what a missing altitude reading looks like, and
both should be treated the exact same way -- naming them
together in a single `except` clause as a tuple, `except
(TypeError, ValueError):`, rather than writing two separate
clauses. Assign `altitude` the value `None`. Using a
`try`/`except` block, attempt to convert `altitude` to a
`float`; catch both `TypeError` and `ValueError` together in
one clause, printing `"cannot process altitude"` if either
occurs.

```starter
altitude = None
# your code here
```

```expected
cannot process altitude
```

```solution
altitude = None

try:
    value = float(altitude)
except (TypeError, ValueError):
    print("cannot process altitude")
```

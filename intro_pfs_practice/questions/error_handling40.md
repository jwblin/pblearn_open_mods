---
id: intro_pfs_practice.error_handling40
type: code
title: Catching two different error types from a missing amplitude
teaches: error_handling
requires: functions_intermed, type_conversion
---
A vibration-analysis tool can fail with more than one error
type depending on what a missing amplitude value looks like,
and both should be treated the exact same way -- naming them
together in a single `except` clause as a tuple, `except
(TypeError, ValueError):`, rather than writing two separate
clauses. Assign `amplitude` the value `None`. Using a
`try`/`except` block, attempt to convert `amplitude` to a
`float`; catch both `TypeError` and `ValueError` together in
one clause, printing `"cannot process amplitude"` if either
occurs.

```starter
amplitude = None
# your code here
```

```expected
cannot process amplitude
```

```solution
amplitude = None

try:
    value = float(amplitude)
except (TypeError, ValueError):
    print("cannot process amplitude")
```

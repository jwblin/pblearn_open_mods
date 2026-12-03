---
id: intro_pfs_practice.error_handling42
type: code
title: Catching two different error types from a missing concentration
teaches: error_handling
requires: functions_intermed, type_conversion
---
An air-quality pipeline can fail with more than one error type
depending on what a missing concentration value looks like,
and both should be treated the exact same way -- naming them
together in a single `except` clause as a tuple, `except
(TypeError, ValueError):`, rather than writing two separate
clauses. Assign `concentration` the value `None`. Using a
`try`/`except` block, attempt to convert `concentration` to a
`float`; catch both `TypeError` and `ValueError` together in
one clause, printing `"cannot process concentration"` if
either occurs.

```starter
concentration = None
# your code here
```

```expected
cannot process concentration
```

```solution
concentration = None

try:
    value = float(concentration)
except (TypeError, ValueError):
    print("cannot process concentration")
```

---
id: intro_pfs_practice.error_handling44
type: code
title: Catching two different error types from a missing dosage
teaches: error_handling
requires: functions_intermed, type_conversion
---
A pharmacy order pipeline can fail with more than one error
type depending on what a missing dosage value looks like, and
both should be treated the exact same way -- naming them
together in a single `except` clause as a tuple, `except
(TypeError, ValueError):`, rather than writing two separate
clauses. Assign `dosage` the value `None`. Using a
`try`/`except` block, attempt to convert `dosage` to a `float`;
catch both `TypeError` and `ValueError` together in one clause,
printing `"cannot process dosage"` if either occurs.

```starter
dosage = None
# your code here
```

```expected
cannot process dosage
```

```solution
dosage = None

try:
    value = float(dosage)
except (TypeError, ValueError):
    print("cannot process dosage")
```

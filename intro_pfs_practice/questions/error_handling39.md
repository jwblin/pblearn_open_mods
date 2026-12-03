---
id: intro_pfs_practice.error_handling39
type: code
title: Catching two different error types from a missing star reading
teaches: error_handling
requires: functions_intermed, type_conversion
---
A photometry pipeline can fail with more than one error type
depending on what a missing reading looks like, and both
should be treated the exact same way -- naming them together in
a single `except` clause as a tuple, `except (TypeError,
ValueError):`, rather than writing two separate clauses. Assign
`reading` the value `None`. Using a `try`/`except` block,
attempt to convert `reading` to a `float`; catch both `TypeError`
and `ValueError` together in one clause, printing `"cannot
process reading"` if either occurs.

```starter
reading = None
# your code here
```

```expected
cannot process reading
```

```solution
reading = None

try:
    value = float(reading)
except (TypeError, ValueError):
    print("cannot process reading")
```

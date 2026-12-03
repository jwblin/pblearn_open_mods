---
id: intro_pfs_practice.error_handling26
type: code
title: Catching a division error from an empty list of star magnitudes
teaches: error_handling
requires: functions_intermed
---
Averaging a list of star magnitudes should handle the case
where the list is empty without crashing. Assign `magnitudes`
the empty list `[]`. Using a `try`/`except` block, attempt to
compute the average of `magnitudes` (its total divided by its
length); if a `ZeroDivisionError` occurs, print `"no magnitudes
to average"` instead of letting the program crash.

```starter
magnitudes = []
# your code here
```

```expected
no magnitudes to average
```

```solution
magnitudes = []

try:
    total = 0
    for m in magnitudes:
        total += m
    average = total / len(magnitudes)
except ZeroDivisionError:
    print("no magnitudes to average")
```

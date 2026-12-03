---
id: intro_pfs_practice.error_handling27
type: code
title: Catching a division error from an empty list of daily rainfall totals
teaches: error_handling
requires: functions_intermed
---
Averaging a list of daily rainfall totals should handle the
case where the list is empty without crashing. Assign `rainfall`
the empty list `[]`. Using a `try`/`except` block, attempt to
compute the average of `rainfall` (its total divided by its
length); if a `ZeroDivisionError` occurs, print `"no rainfall
data to average"` instead of letting the program crash.

```starter
rainfall = []
# your code here
```

```expected
no rainfall data to average
```

```solution
rainfall = []

try:
    total = 0
    for r in rainfall:
        total += r
    average = total / len(rainfall)
except ZeroDivisionError:
    print("no rainfall data to average")
```

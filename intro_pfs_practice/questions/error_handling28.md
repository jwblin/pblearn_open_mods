---
id: intro_pfs_practice.error_handling28
type: code
title: Catching a division error from an empty list of wave heights
teaches: error_handling
requires: functions_intermed
---
Averaging a list of wave heights should handle the case where
the list is empty without crashing. Assign `wave_heights` the
empty list `[]`. Using a `try`/`except` block, attempt to
compute the average of `wave_heights` (its total divided by its
length); if a `ZeroDivisionError` occurs, print `"no wave height
data to average"` instead of letting the program crash.

```starter
wave_heights = []
# your code here
```

```expected
no wave height data to average
```

```solution
wave_heights = []

try:
    total = 0
    for w in wave_heights:
        total += w
    average = total / len(wave_heights)
except ZeroDivisionError:
    print("no wave height data to average")
```

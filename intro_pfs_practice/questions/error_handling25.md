---
id: intro_pfs_practice.error_handling25
type: code
title: Catching a division error from an empty list of titration volumes
teaches: error_handling
requires: functions_intermed
---
Averaging a list of titration volumes should handle the case
where the list is empty without crashing. Assign `volumes` the
empty list `[]`. Using a `try`/`except` block, attempt to
compute the average of `volumes` (its total divided by its
length); if a `ZeroDivisionError` occurs, print `"no volumes to
average"` instead of letting the program crash.

```starter
volumes = []
# your code here
```

```expected
no volumes to average
```

```solution
volumes = []

try:
    total = 0
    for v in volumes:
        total += v
    average = total / len(volumes)
except ZeroDivisionError:
    print("no volumes to average")
```

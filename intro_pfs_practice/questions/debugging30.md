---
id: intro_pfs_practice.debugging30
type: mc
title: Knowing print is required to see a computed soil moisture average
teaches: debugging
requires: functions_intermed
choices:
  - display(average)
  - return average
  - average
  - print(average)
answer: d
---
An agriculture script averages several soil-moisture readings and you want to check that average right after it's computed, before looking anywhere else.

```
def average_moisture(readings):
    average = sum(readings) / len(readings)
    # <-- insert something here to check average
    calibrated = average + 2
    return calibrated
```

Which of the following, inserted at that point, will actually display the value of `average` when this file is run as a script (not typed interactively at a Python prompt)?

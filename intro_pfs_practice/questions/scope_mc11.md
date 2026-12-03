---
id: intro_pfs_practice.scope_mc11
type: mc
title: Predicting whether reassigning an array parameter escapes
teaches: scope
requires: functions_intermed
choices:
  - [9 9 9]
  - Error
  - [9. 9. 9.]
  - [1 2 3]
answer: d
---
Without running any code, what does the following program print?

```
import numpy as np

data = np.array([1, 2, 3])

def replace(arr):
    arr = np.array([9, 9, 9])
    return arr

replace(data)
print(data)
```

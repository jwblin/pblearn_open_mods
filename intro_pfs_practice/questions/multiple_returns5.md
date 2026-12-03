---
id: intro_pfs_practice.multiple_returns5
type: code
title: Returning both the smallest and largest amplitudes at once
teaches: multiple_returns
requires: functions_intermed, numpy_1d_vectorized_ops
---
A scientist wants both the smallest and largest amplitudes from a survey in a single call, rather than computing each separately. Import `numpy` under its conventional alias `np`. Define a function named `range_stats` that takes one parameter, `amplitudes` (an array), and returns two values: the lowest entry, then the highest entry, with no explicit loop. Call `range_stats` with the array built from the list `[11.7, 134.6, 182.9, 23.0, 120.2]`, assigning its two return values to `lowest` and `highest`, and print `lowest`, then print `highest`.

```starter
# your code here
```

```expected
11.7
182.9
```

```tests
import numpy as np
lo2, hi2 = range_stats(np.array([1.2, 4.2, 2.4]))
assert lo2 == 1.2
assert hi2 == 4.2
```

```solution
import numpy as np


def range_stats(amplitudes):
    return amplitudes.min(), amplitudes.max()


lowest, highest = range_stats(np.array([11.7, 134.6, 182.9, 23.0, 120.2]))
print(lowest)
print(highest)
```

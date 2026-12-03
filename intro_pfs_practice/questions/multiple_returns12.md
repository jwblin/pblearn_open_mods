---
id: intro_pfs_practice.multiple_returns12
type: code
title: Returning both the smallest and largest amplitudes at once
teaches: multiple_returns
requires: functions_intermed, numpy_1d_vectorized_ops
---
A scientist wants both the smallest and largest amplitudes from a survey in a single call, rather than computing each separately. Import `numpy` under its conventional alias `np`. Define a function named `range_stats` that takes one parameter, `amplitudes` (an array), and returns two values: the lowest entry, then the highest entry, with no explicit loop. Call `range_stats` with the array built from the list `[166.1, 143.9, 180.5, 143.2, 75.9]`, assigning its two return values to `lowest` and `highest`, and print `lowest`, then print `highest`.

```starter
# your code here
```

```expected
75.9
180.5
```

```tests
import numpy as np
lo2, hi2 = range_stats(np.array([5.9, 9.3, 1.4]))
assert lo2 == 1.4
assert hi2 == 9.3
```

```solution
import numpy as np


def range_stats(amplitudes):
    return amplitudes.min(), amplitudes.max()


lowest, highest = range_stats(np.array([166.1, 143.9, 180.5, 143.2, 75.9]))
print(lowest)
print(highest)
```

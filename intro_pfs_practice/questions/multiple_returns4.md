---
id: intro_pfs_practice.multiple_returns4
type: code
title: Returning both the smallest and largest voltages at once
teaches: multiple_returns
requires: functions_intermed, numpy_1d_vectorized_ops
---
A scientist wants both the smallest and largest voltages from a survey in a single call, rather than computing each separately. Import `numpy` under its conventional alias `np`. Define a function named `range_stats` that takes one parameter, `voltages` (an array), and returns two values: the lowest entry, then the highest entry, with no explicit loop. Call `range_stats` with the array built from the list `[167.1, 116.9, 131.4, 118.9, 16.5]`, assigning its two return values to `lowest` and `highest`, and print `lowest`, then print `highest`.

```starter
# your code here
```

```expected
16.5
167.1
```

```tests
import numpy as np
lo2, hi2 = range_stats(np.array([5.7, 2.9, 4.8]))
assert lo2 == 2.9
assert hi2 == 5.7
```

```solution
import numpy as np


def range_stats(voltages):
    return voltages.min(), voltages.max()


lowest, highest = range_stats(np.array([167.1, 116.9, 131.4, 118.9, 16.5]))
print(lowest)
print(highest)
```

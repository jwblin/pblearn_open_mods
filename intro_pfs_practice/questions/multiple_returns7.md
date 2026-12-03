---
id: intro_pfs_practice.multiple_returns7
type: code
title: Returning both the smallest and largest densities at once
teaches: multiple_returns
requires: functions_intermed, numpy_1d_vectorized_ops
---
A scientist wants both the smallest and largest densities from a survey in a single call, rather than computing each separately. Import `numpy` under its conventional alias `np`. Define a function named `range_stats` that takes one parameter, `densities` (an array), and returns two values: the lowest entry, then the highest entry, with no explicit loop. Call `range_stats` with the array built from the list `[128.7, 63.7, 146.2, 101.4, 50.5]`, assigning its two return values to `lowest` and `highest`, and print `lowest`, then print `highest`.

```starter
# your code here
```

```expected
50.5
146.2
```

```tests
import numpy as np
lo2, hi2 = range_stats(np.array([6.6, 1.4, 5.0]))
assert lo2 == 1.4
assert hi2 == 6.6
```

```solution
import numpy as np


def range_stats(densities):
    return densities.min(), densities.max()


lowest, highest = range_stats(np.array([128.7, 63.7, 146.2, 101.4, 50.5]))
print(lowest)
print(highest)
```

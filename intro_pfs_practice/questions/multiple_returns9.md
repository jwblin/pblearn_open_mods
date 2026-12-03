---
id: intro_pfs_practice.multiple_returns9
type: code
title: Returning both the smallest and largest depths at once
teaches: multiple_returns
requires: functions_intermed, numpy_1d_vectorized_ops
---
A scientist wants both the smallest and largest depths from a survey in a single call, rather than computing each separately. Import `numpy` under its conventional alias `np`. Define a function named `range_stats` that takes one parameter, `depths` (an array), and returns two values: the lowest entry, then the highest entry, with no explicit loop. Call `range_stats` with the array built from the list `[22.2, 39.7, 106.1, 56.6, 110.8]`, assigning its two return values to `lowest` and `highest`, and print `lowest`, then print `highest`.

```starter
# your code here
```

```expected
22.2
110.8
```

```tests
import numpy as np
lo2, hi2 = range_stats(np.array([5.3, 6.2, 5.9]))
assert lo2 == 5.3
assert hi2 == 6.2
```

```solution
import numpy as np


def range_stats(depths):
    return depths.min(), depths.max()


lowest, highest = range_stats(np.array([22.2, 39.7, 106.1, 56.6, 110.8]))
print(lowest)
print(highest)
```

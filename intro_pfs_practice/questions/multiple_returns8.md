---
id: intro_pfs_practice.multiple_returns8
type: code
title: Returning both the smallest and largest thicknesses at once
teaches: multiple_returns
requires: functions_intermed, numpy_1d_vectorized_ops
---
A scientist wants both the smallest and largest thicknesses from a survey in a single call, rather than computing each separately. Import `numpy` under its conventional alias `np`. Define a function named `range_stats` that takes one parameter, `thicknesses` (an array), and returns two values: the lowest entry, then the highest entry, with no explicit loop. Call `range_stats` with the array built from the list `[115.8, 10.5, 133.2, 26.8, 133.5]`, assigning its two return values to `lowest` and `highest`, and print `lowest`, then print `highest`.

```starter
# your code here
```

```expected
10.5
133.5
```

```tests
import numpy as np
lo2, hi2 = range_stats(np.array([4.1, 1.3, 10.0]))
assert lo2 == 1.3
assert hi2 == 10.0
```

```solution
import numpy as np


def range_stats(thicknesses):
    return thicknesses.min(), thicknesses.max()


lowest, highest = range_stats(np.array([115.8, 10.5, 133.2, 26.8, 133.5]))
print(lowest)
print(highest)
```

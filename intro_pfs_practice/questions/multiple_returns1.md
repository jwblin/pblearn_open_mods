---
id: intro_pfs_practice.multiple_returns1
type: code
title: Returning both the smallest and largest thicknesses at once
teaches: multiple_returns
requires: functions_intermed, numpy_1d_vectorized_ops
---
A scientist wants both the smallest and largest thicknesses from a survey in a single call, rather than computing each separately. Import `numpy` under its conventional alias `np`. Define a function named `range_stats` that takes one parameter, `thicknesses` (an array), and returns two values: the lowest entry, then the highest entry, with no explicit loop. Call `range_stats` with the array built from the list `[139.6, 27.4, 127.4, 170.0, 168.6]`, assigning its two return values to `lowest` and `highest`, and print `lowest`, then print `highest`.

```starter
# your code here
```

```expected
27.4
170.0
```

```tests
import numpy as np
lo2, hi2 = range_stats(np.array([5.6, 6.7, 4.3]))
assert lo2 == 4.3
assert hi2 == 6.7
```

```solution
import numpy as np


def range_stats(thicknesses):
    return thicknesses.min(), thicknesses.max()


lowest, highest = range_stats(np.array([139.6, 27.4, 127.4, 170.0, 168.6]))
print(lowest)
print(highest)
```

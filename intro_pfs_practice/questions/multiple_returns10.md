---
id: intro_pfs_practice.multiple_returns10
type: code
title: Returning both the smallest and largest pressures at once
teaches: multiple_returns
requires: functions_intermed, numpy_1d_vectorized_ops
---
A scientist wants both the smallest and largest pressures from a survey in a single call, rather than computing each separately. Import `numpy` under its conventional alias `np`. Define a function named `range_stats` that takes one parameter, `pressures` (an array), and returns two values: the lowest entry, then the highest entry, with no explicit loop. Call `range_stats` with the array built from the list `[65.9, 50.2, 142.0, 91.5, 108.9]`, assigning its two return values to `lowest` and `highest`, and print `lowest`, then print `highest`.

```starter
# your code here
```

```expected
50.2
142.0
```

```tests
import numpy as np
lo2, hi2 = range_stats(np.array([9.2, 1.1, 3.5]))
assert lo2 == 1.1
assert hi2 == 9.2
```

```solution
import numpy as np


def range_stats(pressures):
    return pressures.min(), pressures.max()


lowest, highest = range_stats(np.array([65.9, 50.2, 142.0, 91.5, 108.9]))
print(lowest)
print(highest)
```

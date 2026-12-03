---
id: intro_pfs_practice.multiple_returns3
type: code
title: Returning both the smallest and largest pressures at once
teaches: multiple_returns
requires: functions_intermed, numpy_1d_vectorized_ops
---
A scientist wants both the smallest and largest pressures from a survey in a single call, rather than computing each separately. Import `numpy` under its conventional alias `np`. Define a function named `range_stats` that takes one parameter, `pressures` (an array), and returns two values: the lowest entry, then the highest entry, with no explicit loop. Call `range_stats` with the array built from the list `[192.3, 194.5, 169.3, 27.3, 24.3]`, assigning its two return values to `lowest` and `highest`, and print `lowest`, then print `highest`.

```starter
# your code here
```

```expected
24.3
194.5
```

```tests
import numpy as np
lo2, hi2 = range_stats(np.array([3.6, 4.2, 7.3]))
assert lo2 == 3.6
assert hi2 == 7.3
```

```solution
import numpy as np


def range_stats(pressures):
    return pressures.min(), pressures.max()


lowest, highest = range_stats(np.array([192.3, 194.5, 169.3, 27.3, 24.3]))
print(lowest)
print(highest)
```

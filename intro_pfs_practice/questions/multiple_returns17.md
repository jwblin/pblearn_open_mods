---
id: intro_pfs_practice.multiple_returns17
type: code
title: Returning both the smallest and largest pressures at once
teaches: multiple_returns
requires: functions_intermed, numpy_1d_vectorized_ops
---
A scientist wants both the smallest and largest pressures from a survey in a single call, rather than computing each separately. Import `numpy` under its conventional alias `np`. Define a function named `range_stats` that takes one parameter, `pressures` (an array), and returns two values: the lowest entry, then the highest entry, with no explicit loop. Call `range_stats` with the array built from the list `[188.9, 122.9, 26.6, 150.4, 43.1]`, assigning its two return values to `lowest` and `highest`, and print `lowest`, then print `highest`.

```starter
# your code here
```

```expected
26.6
188.9
```

```tests
import numpy as np
lo2, hi2 = range_stats(np.array([7.4, 7.1, 9.5]))
assert lo2 == 7.1
assert hi2 == 9.5
```

```solution
import numpy as np


def range_stats(pressures):
    return pressures.min(), pressures.max()


lowest, highest = range_stats(np.array([188.9, 122.9, 26.6, 150.4, 43.1]))
print(lowest)
print(highest)
```

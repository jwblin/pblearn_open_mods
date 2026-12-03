---
id: intro_pfs_practice.multiple_returns11
type: code
title: Returning both the smallest and largest voltages at once
teaches: multiple_returns
requires: functions_intermed, numpy_1d_vectorized_ops
---
A scientist wants both the smallest and largest voltages from a survey in a single call, rather than computing each separately. Import `numpy` under its conventional alias `np`. Define a function named `range_stats` that takes one parameter, `voltages` (an array), and returns two values: the lowest entry, then the highest entry, with no explicit loop. Call `range_stats` with the array built from the list `[117.0, 20.3, 153.3, 86.3, 70.1]`, assigning its two return values to `lowest` and `highest`, and print `lowest`, then print `highest`.

```starter
# your code here
```

```expected
20.3
153.3
```

```tests
import numpy as np
lo2, hi2 = range_stats(np.array([2.7, 9.7, 1.4]))
assert lo2 == 1.4
assert hi2 == 9.7
```

```solution
import numpy as np


def range_stats(voltages):
    return voltages.min(), voltages.max()


lowest, highest = range_stats(np.array([117.0, 20.3, 153.3, 86.3, 70.1]))
print(lowest)
print(highest)
```

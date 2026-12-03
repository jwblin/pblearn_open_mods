---
id: intro_pfs_practice.multiple_returns6
type: code
title: Returning both the smallest and largest flows at once
teaches: multiple_returns
requires: functions_intermed, numpy_1d_vectorized_ops
---
A scientist wants both the smallest and largest flows from a survey in a single call, rather than computing each separately. Import `numpy` under its conventional alias `np`. Define a function named `range_stats` that takes one parameter, `flows` (an array), and returns two values: the lowest entry, then the highest entry, with no explicit loop. Call `range_stats` with the array built from the list `[173.5, 148.3, 180.3, 51.4, 146.6]`, assigning its two return values to `lowest` and `highest`, and print `lowest`, then print `highest`.

```starter
# your code here
```

```expected
51.4
180.3
```

```tests
import numpy as np
lo2, hi2 = range_stats(np.array([7.3, 5.6, 9.2]))
assert lo2 == 5.6
assert hi2 == 9.2
```

```solution
import numpy as np


def range_stats(flows):
    return flows.min(), flows.max()


lowest, highest = range_stats(np.array([173.5, 148.3, 180.3, 51.4, 146.6]))
print(lowest)
print(highest)
```

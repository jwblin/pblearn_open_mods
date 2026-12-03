---
id: intro_pfs_practice.multiple_returns49
type: code
title: Returning both an above-threshold and at-or-below count of flows at once
teaches: multiple_returns
requires: functions_intermed, numpy_1d_vectorized_indexing
---
A researcher wants both how many flows in a batch are greater than a threshold and how many are at or below it, from one call. Import `numpy` under its conventional alias `np`. Define a function named `flows_split` that takes two parameters, `flows` (an array) and `threshold`, and returns two values: how many entries of `flows` are greater than `threshold`, then how many are at or below it, with no explicit loop. Call `flows_split` with the array built from the list `[3.4, 8.4, 7.8, 4.3, 3.6]` as `flows` and `6.2` as `threshold`, assigning its two return values to `count_above` and `count_at_or_below`, and print `count_above`, then print `count_at_or_below`.

```starter
# your code here
```

```expected
2
3
```

```tests
import numpy as np
ca2, cb2 = flows_split(np.array([1.0, 5.0, 2.0]), 3.0)
assert ca2 == 1
assert cb2 == 2
```

```solution
import numpy as np


def flows_split(flows, threshold):
    above_mask = flows > threshold
    count_above = above_mask.sum()
    count_at_or_below = len(flows) - count_above
    return count_above, count_at_or_below


count_above, count_at_or_below = flows_split(
    np.array([3.4, 8.4, 7.8, 4.3, 3.6]), 6.2
)
print(count_above)
print(count_at_or_below)
```

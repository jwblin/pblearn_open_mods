---
id: intro_pfs_practice.multiple_returns43
type: code
title: Returning both an above-threshold and at-or-below count of densities at once
teaches: multiple_returns
requires: functions_intermed, numpy_1d_vectorized_indexing
---
A researcher wants both how many densities in a batch are greater than a threshold and how many are at or below it, from one call. Import `numpy` under its conventional alias `np`. Define a function named `density_split` that takes two parameters, `densities` (an array) and `threshold`, and returns two values: how many entries of `densities` are greater than `threshold`, then how many are at or below it, with no explicit loop. Call `density_split` with the array built from the list `[2.6, 6.8, 5.2, 5.7, 5.0]` as `densities` and `3.3` as `threshold`, assigning its two return values to `count_above` and `count_at_or_below`, and print `count_above`, then print `count_at_or_below`.

```starter
# your code here
```

```expected
4
1
```

```tests
import numpy as np
ca2, cb2 = density_split(np.array([1.0, 5.0, 2.0]), 3.0)
assert ca2 == 1
assert cb2 == 2
```

```solution
import numpy as np


def density_split(densities, threshold):
    above_mask = densities > threshold
    count_above = above_mask.sum()
    count_at_or_below = len(densities) - count_above
    return count_above, count_at_or_below


count_above, count_at_or_below = density_split(
    np.array([2.6, 6.8, 5.2, 5.7, 5.0]), 3.3
)
print(count_above)
print(count_at_or_below)
```

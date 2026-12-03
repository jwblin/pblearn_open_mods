---
id: intro_pfs_practice.multiple_returns37
type: code
title: Returning both an above-threshold and at-or-below count of thicknesses at once
teaches: multiple_returns
requires: functions_intermed, numpy_1d_vectorized_indexing
---
A researcher wants both how many thicknesses in a batch are greater than a threshold and how many are at or below it, from one call. Import `numpy` under its conventional alias `np`. Define a function named `thicknesses_split` that takes two parameters, `thicknesses` (an array) and `threshold`, and returns two values: how many entries of `thicknesses` are greater than `threshold`, then how many are at or below it, with no explicit loop. Call `thicknesses_split` with the array built from the list `[5.1, 4.2, 7.5, 8.3, 7.9]` as `thicknesses` and `7.7` as `threshold`, assigning its two return values to `count_above` and `count_at_or_below`, and print `count_above`, then print `count_at_or_below`.

```starter
# your code here
```

```expected
2
3
```

```tests
import numpy as np
ca2, cb2 = thicknesses_split(np.array([1.0, 5.0, 2.0]), 3.0)
assert ca2 == 1
assert cb2 == 2
```

```solution
import numpy as np


def thicknesses_split(thicknesses, threshold):
    above_mask = thicknesses > threshold
    count_above = above_mask.sum()
    count_at_or_below = len(thicknesses) - count_above
    return count_above, count_at_or_below


count_above, count_at_or_below = thicknesses_split(
    np.array([5.1, 4.2, 7.5, 8.3, 7.9]), 7.7
)
print(count_above)
print(count_at_or_below)
```

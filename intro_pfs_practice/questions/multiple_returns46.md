---
id: intro_pfs_practice.multiple_returns46
type: code
title: Returning both an above-threshold and at-or-below count of pressures at once
teaches: multiple_returns
requires: functions_intermed, numpy_1d_vectorized_indexing
---
A researcher wants both how many pressures in a batch are greater than a threshold and how many are at or below it, from one call. Import `numpy` under its conventional alias `np`. Define a function named `pressures_split` that takes two parameters, `pressures` (an array) and `threshold`, and returns two values: how many entries of `pressures` are greater than `threshold`, then how many are at or below it, with no explicit loop. Call `pressures_split` with the array built from the list `[1.6, 9.8, 4.0, 6.1, 8.1]` as `pressures` and `3.4` as `threshold`, assigning its two return values to `count_above` and `count_at_or_below`, and print `count_above`, then print `count_at_or_below`.

```starter
# your code here
```

```expected
4
1
```

```tests
import numpy as np
ca2, cb2 = pressures_split(np.array([1.0, 5.0, 2.0]), 3.0)
assert ca2 == 1
assert cb2 == 2
```

```solution
import numpy as np


def pressures_split(pressures, threshold):
    above_mask = pressures > threshold
    count_above = above_mask.sum()
    count_at_or_below = len(pressures) - count_above
    return count_above, count_at_or_below


count_above, count_at_or_below = pressures_split(
    np.array([1.6, 9.8, 4.0, 6.1, 8.1]), 3.4
)
print(count_above)
print(count_at_or_below)
```

---
id: intro_pfs_practice.multiple_returns40
type: code
title: Returning both an above-threshold and at-or-below count of voltages at once
teaches: multiple_returns
requires: functions_intermed, numpy_1d_vectorized_indexing
---
A researcher wants both how many voltages in a batch are greater than a threshold and how many are at or below it, from one call. Import `numpy` under its conventional alias `np`. Define a function named `voltages_split` that takes two parameters, `voltages` (an array) and `threshold`, and returns two values: how many entries of `voltages` are greater than `threshold`, then how many are at or below it, with no explicit loop. Call `voltages_split` with the array built from the list `[5.9, 9.6, 9.0, 8.2, 7.9]` as `voltages` and `8.6` as `threshold`, assigning its two return values to `count_above` and `count_at_or_below`, and print `count_above`, then print `count_at_or_below`.

```starter
# your code here
```

```expected
2
3
```

```tests
import numpy as np
ca2, cb2 = voltages_split(np.array([1.0, 5.0, 2.0]), 3.0)
assert ca2 == 1
assert cb2 == 2
```

```solution
import numpy as np


def voltages_split(voltages, threshold):
    above_mask = voltages > threshold
    count_above = above_mask.sum()
    count_at_or_below = len(voltages) - count_above
    return count_above, count_at_or_below


count_above, count_at_or_below = voltages_split(
    np.array([5.9, 9.6, 9.0, 8.2, 7.9]), 8.6
)
print(count_above)
print(count_at_or_below)
```

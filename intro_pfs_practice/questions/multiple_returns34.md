---
id: intro_pfs_practice.multiple_returns34
type: code
title: Returning both an above-threshold and at-or-below count of amplitudes at once
teaches: multiple_returns
requires: functions_intermed, numpy_1d_vectorized_indexing
---
A researcher wants both how many amplitudes in a batch are greater than a threshold and how many are at or below it, from one call. Import `numpy` under its conventional alias `np`. Define a function named `amplitudes_split` that takes two parameters, `amplitudes` (an array) and `threshold`, and returns two values: how many entries of `amplitudes` are greater than `threshold`, then how many are at or below it, with no explicit loop. Call `amplitudes_split` with the array built from the list `[8.8, 6.9, 1.4, 3.5, 8.5]` as `amplitudes` and `1.7` as `threshold`, assigning its two return values to `count_above` and `count_at_or_below`, and print `count_above`, then print `count_at_or_below`.

```starter
# your code here
```

```expected
4
1
```

```tests
import numpy as np
ca2, cb2 = amplitudes_split(np.array([1.0, 5.0, 2.0]), 3.0)
assert ca2 == 1
assert cb2 == 2
```

```solution
import numpy as np


def amplitudes_split(amplitudes, threshold):
    above_mask = amplitudes > threshold
    count_above = above_mask.sum()
    count_at_or_below = len(amplitudes) - count_above
    return count_above, count_at_or_below


count_above, count_at_or_below = amplitudes_split(
    np.array([8.8, 6.9, 1.4, 3.5, 8.5]), 1.7
)
print(count_above)
print(count_at_or_below)
```

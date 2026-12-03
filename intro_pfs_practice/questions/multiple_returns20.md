---
id: intro_pfs_practice.multiple_returns20
type: code
title: Returning both a valid and an invalid count of amplitudes at once
teaches: multiple_returns
requires: functions_intermed, numpy_1d_vectorized_indexing
---
A monitoring team wants both how many amplitudes in a batch are usable and how many are a logged sentinel value, from a single call. Import `numpy` under its conventional alias `np`. Define a function named `valid_invalid_counts` that takes two parameters, `amplitudes` (an array) and `sentinel`, and returns two values: how many entries of `amplitudes` aren't equal to `sentinel`, then how many are, with no explicit loop. Call `valid_invalid_counts` with the array built from the list `[11.4, -999, 5.6, 10.1, -999, 12.0]` as `amplitudes` and `-999` as `sentinel`, assigning its two return values to `valid_count` and `invalid_count`, and print `valid_count`, then print `invalid_count`.

```starter
# your code here
```

```expected
4
2
```

```tests
import numpy as np
vc2, ic2 = valid_invalid_counts(np.array([1.7, -999, 5.9]), -999)
assert vc2 == 2
assert ic2 == 1
```

```solution
import numpy as np


def valid_invalid_counts(amplitudes, sentinel):
    invalid_mask = amplitudes == sentinel
    invalid_count = invalid_mask.sum()
    valid_count = len(amplitudes) - invalid_count
    return valid_count, invalid_count


valid_count, invalid_count = valid_invalid_counts(
    np.array([11.4, -999, 5.6, 10.1, -999, 12.0]), -999
)
print(valid_count)
print(invalid_count)
```

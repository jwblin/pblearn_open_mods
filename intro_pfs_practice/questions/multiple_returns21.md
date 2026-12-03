---
id: intro_pfs_practice.multiple_returns21
type: code
title: Returning both a valid and an invalid count of flows at once
teaches: multiple_returns
requires: functions_intermed, numpy_1d_vectorized_indexing
---
A monitoring team wants both how many flows in a batch are usable and how many are a logged sentinel value, from a single call. Import `numpy` under its conventional alias `np`. Define a function named `valid_invalid_counts` that takes two parameters, `flows` (an array) and `sentinel`, and returns two values: how many entries of `flows` aren't equal to `sentinel`, then how many are, with no explicit loop. Call `valid_invalid_counts` with the array built from the list `[14.3, -999, 4.2, 4.5, -999, 10.4]` as `flows` and `-999` as `sentinel`, assigning its two return values to `valid_count` and `invalid_count`, and print `valid_count`, then print `invalid_count`.

```starter
# your code here
```

```expected
4
2
```

```tests
import numpy as np
vc2, ic2 = valid_invalid_counts(np.array([1.5, -999, 8.4]), -999)
assert vc2 == 2
assert ic2 == 1
```

```solution
import numpy as np


def valid_invalid_counts(flows, sentinel):
    invalid_mask = flows == sentinel
    invalid_count = invalid_mask.sum()
    valid_count = len(flows) - invalid_count
    return valid_count, invalid_count


valid_count, invalid_count = valid_invalid_counts(
    np.array([14.3, -999, 4.2, 4.5, -999, 10.4]), -999
)
print(valid_count)
print(invalid_count)
```

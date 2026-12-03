---
id: intro_pfs_practice.functions_intermed10
type: code
title: Packaging a threshold filter into a reusable function (voltages)
teaches: functions_intermed
requires: functions_basic, conditionals, numpy_1d_vectorized_indexing
---
A lab wants a reusable way to filter out-of-range voltages from any array handed to it. Import `numpy` under its conventional alias `np`. Define a function named `above_threshold` that takes two parameters, `voltages` and `threshold`, and returns just the entries of `voltages` that are greater than `threshold`, with no explicit loop. Call `above_threshold`, passing the array built from the list `[14.8, 5.9, 1.2, 6.3, 5.0]` as `voltages` and `3.6` as `threshold`, and print the result.

```starter
# your code here
```

```expected
[14.8  5.9  6.3  5. ]
```

```tests
import numpy as np
result2 = above_threshold(np.array([1.6, 2.7, 13.1, 1.7]), 8.7)
assert list(result2) == [13.1]
```

```solution
import numpy as np


def above_threshold(voltages, threshold):
    return voltages[voltages > threshold]


print(above_threshold(np.array([14.8, 5.9, 1.2, 6.3, 5.0]), 3.6))
```

---
id: intro_pfs_practice.functions_intermed13
type: code
title: Packaging a threshold filter into a reusable function (amplitudes)
teaches: functions_intermed
requires: functions_basic, conditionals, numpy_1d_vectorized_indexing
---
A lab wants a reusable way to filter out-of-range amplitudes from any array handed to it. Import `numpy` under its conventional alias `np`. Define a function named `above_threshold` that takes two parameters, `amplitudes` and `threshold`, and returns just the entries of `amplitudes` that are greater than `threshold`, with no explicit loop. Call `above_threshold`, passing the array built from the list `[3.3, 12.9, 2.7, 6.9, 3.0]` as `amplitudes` and `6.6` as `threshold`, and print the result.

```starter
# your code here
```

```expected
[12.9  6.9]
```

```tests
import numpy as np
result2 = above_threshold(np.array([5.3, 7.0, 11.0, 8.6]), 6.7)
assert list(result2) == [7.0, 11.0, 8.6]
```

```solution
import numpy as np


def above_threshold(amplitudes, threshold):
    return amplitudes[amplitudes > threshold]


print(above_threshold(np.array([3.3, 12.9, 2.7, 6.9, 3.0]), 6.6))
```

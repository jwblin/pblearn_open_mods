---
id: intro_pfs_practice.functions_intermed11
type: code
title: Packaging a threshold filter into a reusable function (depths)
teaches: functions_intermed
requires: functions_basic, conditionals, numpy_1d_vectorized_indexing
---
A lab wants a reusable way to filter out-of-range depths from any array handed to it. Import `numpy` under its conventional alias `np`. Define a function named `above_limit` that takes two parameters, `depths` and `threshold`, and returns just the entries of `depths` that are greater than `threshold`, with no explicit loop. Call `above_limit`, passing the array built from the list `[3.9, 3.7, 12.5, 5.2, 3.6]` as `depths` and `7.6` as `threshold`, and print the result.

```starter
# your code here
```

```expected
[12.5]
```

```tests
import numpy as np
result2 = above_limit(np.array([10.7, 8.3, 13.0, 6.6]), 10.0)
assert list(result2) == [10.7, 13.0]
```

```solution
import numpy as np


def above_limit(depths, threshold):
    return depths[depths > threshold]


print(above_limit(np.array([3.9, 3.7, 12.5, 5.2, 3.6]), 7.6))
```

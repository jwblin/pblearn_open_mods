---
id: intro_pfs_practice.functions_intermed4
type: code
title: Packaging a threshold filter into a reusable function (depths)
teaches: functions_intermed
requires: functions_basic, conditionals, numpy_1d_vectorized_indexing
---
A lab wants a reusable way to filter out-of-range depths from any array handed to it. Import `numpy` under its conventional alias `np`. Define a function named `above_threshold` that takes two parameters, `depths` and `threshold`, and returns just the entries of `depths` that are greater than `threshold`, with no explicit loop. Call `above_threshold`, passing the array built from the list `[14.8, 1.4, 11.3, 13.2, 10.1]` as `depths` and `4.3` as `threshold`, and print the result.

```starter
# your code here
```

```expected
[14.8 11.3 13.2 10.1]
```

```tests
import numpy as np
result2 = above_threshold(np.array([12.2, 11.2, 3.7, 10.0]), 5.6)
assert list(result2) == [12.2, 11.2, 10.0]
```

```solution
import numpy as np


def above_threshold(depths, threshold):
    return depths[depths > threshold]


print(above_threshold(np.array([14.8, 1.4, 11.3, 13.2, 10.1]), 4.3))
```

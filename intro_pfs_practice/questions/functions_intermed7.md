---
id: intro_pfs_practice.functions_intermed7
type: code
title: Packaging a threshold filter into a reusable function (flows)
teaches: functions_intermed
requires: functions_basic, conditionals, numpy_1d_vectorized_indexing
---
A lab wants a reusable way to filter out-of-range flows from any array handed to it. Import `numpy` under its conventional alias `np`. Define a function named `above_threshold` that takes two parameters, `flows` and `threshold`, and returns just the entries of `flows` that are greater than `threshold`, with no explicit loop. Call `above_threshold`, passing the array built from the list `[13.7, 10.1, 14.9, 3.8, 7.4]` as `flows` and `12.7` as `threshold`, and print the result.

```starter
# your code here
```

```expected
[13.7 14.9]
```

```tests
import numpy as np
result2 = above_threshold(np.array([7.2, 12.0, 8.9, 2.7]), 3.6)
assert list(result2) == [7.2, 12.0, 8.9]
```

```solution
import numpy as np


def above_threshold(flows, threshold):
    return flows[flows > threshold]


print(above_threshold(np.array([13.7, 10.1, 14.9, 3.8, 7.4]), 12.7))
```

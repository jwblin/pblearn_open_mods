---
id: intro_pfs_practice.functions_intermed2
type: code
title: Packaging a threshold filter into a reusable function (pressures)
teaches: functions_intermed
requires: functions_basic, conditionals, numpy_1d_vectorized_indexing
---
A lab wants a reusable way to filter out-of-range pressures from any array handed to it. Import `numpy` under its conventional alias `np`. Define a function named `above_limit` that takes two parameters, `pressures` and `threshold`, and returns just the entries of `pressures` that are greater than `threshold`, with no explicit loop. Call `above_limit`, passing the array built from the list `[2.9, 8.5, 7.3, 6.8, 14.9]` as `pressures` and `4.0` as `threshold`, and print the result.

```starter
# your code here
```

```expected
[ 8.5  7.3  6.8 14.9]
```

```tests
import numpy as np
result2 = above_limit(np.array([1.3, 14.2, 6.6, 3.8]), 5.6)
assert list(result2) == [14.2, 6.6]
```

```solution
import numpy as np


def above_limit(pressures, threshold):
    return pressures[pressures > threshold]


print(above_limit(np.array([2.9, 8.5, 7.3, 6.8, 14.9]), 4.0))
```

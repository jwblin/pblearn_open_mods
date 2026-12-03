---
id: intro_pfs_practice.functions_intermed9
type: code
title: Packaging a threshold filter into a reusable function (pressures)
teaches: functions_intermed
requires: functions_basic, conditionals, numpy_1d_vectorized_indexing
---
A lab wants a reusable way to filter out-of-range pressures from any array handed to it. Import `numpy` under its conventional alias `np`. Define a function named `above_cutoff` that takes two parameters, `pressures` and `threshold`, and returns just the entries of `pressures` that are greater than `threshold`, with no explicit loop. Call `above_cutoff`, passing the array built from the list `[9.6, 9.9, 1.5, 2.6, 2.9]` as `pressures` and `7.6` as `threshold`, and print the result.

```starter
# your code here
```

```expected
[9.6 9.9]
```

```tests
import numpy as np
result2 = above_cutoff(np.array([10.7, 14.6, 11.7, 4.6]), 12.3)
assert list(result2) == [14.6]
```

```solution
import numpy as np


def above_cutoff(pressures, threshold):
    return pressures[pressures > threshold]


print(above_cutoff(np.array([9.6, 9.9, 1.5, 2.6, 2.9]), 7.6))
```

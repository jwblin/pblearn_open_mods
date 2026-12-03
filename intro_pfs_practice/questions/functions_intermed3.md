---
id: intro_pfs_practice.functions_intermed3
type: code
title: Packaging a threshold filter into a reusable function (voltages)
teaches: functions_intermed
requires: functions_basic, conditionals, numpy_1d_vectorized_indexing
---
A lab wants a reusable way to filter out-of-range voltages from any array handed to it. Import `numpy` under its conventional alias `np`. Define a function named `above_cutoff` that takes two parameters, `voltages` and `threshold`, and returns just the entries of `voltages` that are greater than `threshold`, with no explicit loop. Call `above_cutoff`, passing the array built from the list `[6.1, 14.4, 3.9, 4.0, 9.2]` as `voltages` and `9.6` as `threshold`, and print the result.

```starter
# your code here
```

```expected
[14.4]
```

```tests
import numpy as np
result2 = above_cutoff(np.array([14.4, 12.7, 6.0, 3.9]), 12.7)
assert list(result2) == [14.4]
```

```solution
import numpy as np


def above_cutoff(voltages, threshold):
    return voltages[voltages > threshold]


print(above_cutoff(np.array([6.1, 14.4, 3.9, 4.0, 9.2]), 9.6))
```

---
id: intro_pfs_practice.functions_intermed1
type: code
title: Packaging a threshold filter into a reusable function (readings)
teaches: functions_intermed
requires: functions_basic, conditionals, numpy_1d_vectorized_indexing
---
A lab wants a reusable way to filter out-of-range readings from any array handed to it. Import `numpy` under its conventional alias `np`. Define a function named `above_threshold` that takes two parameters, `readings` and `threshold`, and returns just the entries of `readings` that are greater than `threshold`, with no explicit loop. Call `above_threshold`, passing the array built from the list `[1.2, 2.6, 6.5, 10.6, 2.9]` as `readings` and `2.3` as `threshold`, and print the result.

```starter
# your code here
```

```expected
[ 2.6  6.5 10.6  2.9]
```

```tests
import numpy as np
result2 = above_threshold(np.array([4.2, 11.6, 3.1, 11.4]), 8.7)
assert list(result2) == [11.6, 11.4]
```

```solution
import numpy as np


def above_threshold(readings, threshold):
    return readings[readings > threshold]


print(above_threshold(np.array([1.2, 2.6, 6.5, 10.6, 2.9]), 2.3))
```

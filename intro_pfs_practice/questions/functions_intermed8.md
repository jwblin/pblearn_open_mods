---
id: intro_pfs_practice.functions_intermed8
type: code
title: Packaging a threshold filter into a reusable function (readings)
teaches: functions_intermed
requires: functions_basic, conditionals, numpy_1d_vectorized_indexing
---
A lab wants a reusable way to filter out-of-range readings from any array handed to it. Import `numpy` under its conventional alias `np`. Define a function named `above_limit` that takes two parameters, `readings` and `threshold`, and returns just the entries of `readings` that are greater than `threshold`, with no explicit loop. Call `above_limit`, passing the array built from the list `[14.8, 2.7, 3.7, 5.7, 11.0]` as `readings` and `13.0` as `threshold`, and print the result.

```starter
# your code here
```

```expected
[14.8]
```

```tests
import numpy as np
result2 = above_limit(np.array([7.7, 8.0, 12.0, 4.9]), 7.5)
assert list(result2) == [7.7, 8.0, 12.0]
```

```solution
import numpy as np


def above_limit(readings, threshold):
    return readings[readings > threshold]


print(above_limit(np.array([14.8, 2.7, 3.7, 5.7, 11.0]), 13.0))
```

---
id: intro_pfs_practice.functions_intermed5
type: code
title: Packaging a threshold filter into a reusable function (concentrations)
teaches: functions_intermed
requires: functions_basic, conditionals, numpy_1d_vectorized_indexing
---
A lab wants a reusable way to filter out-of-range concentrations from any array handed to it. Import `numpy` under its conventional alias `np`. Define a function named `above_limit` that takes two parameters, `concentrations` and `threshold`, and returns just the entries of `concentrations` that are greater than `threshold`, with no explicit loop. Call `above_limit`, passing the array built from the list `[1.6, 5.7, 5.7, 6.5, 10.1]` as `concentrations` and `8.7` as `threshold`, and print the result.

```starter
# your code here
```

```expected
[10.1]
```

```tests
import numpy as np
result2 = above_limit(np.array([14.5, 14.7, 14.9, 12.1]), 13.0)
assert list(result2) == [14.5, 14.7, 14.9]
```

```solution
import numpy as np


def above_limit(concentrations, threshold):
    return concentrations[concentrations > threshold]


print(above_limit(np.array([1.6, 5.7, 5.7, 6.5, 10.1]), 8.7))
```

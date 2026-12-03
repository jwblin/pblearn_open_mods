---
id: intro_pfs_practice.functions_intermed12
type: code
title: Packaging a threshold filter into a reusable function (concentrations)
teaches: functions_intermed
requires: functions_basic, conditionals, numpy_1d_vectorized_indexing
---
A lab wants a reusable way to filter out-of-range concentrations from any array handed to it. Import `numpy` under its conventional alias `np`. Define a function named `above_cutoff` that takes two parameters, `concentrations` and `threshold`, and returns just the entries of `concentrations` that are greater than `threshold`, with no explicit loop. Call `above_cutoff`, passing the array built from the list `[11.0, 7.5, 11.0, 7.5, 2.9]` as `concentrations` and `3.9` as `threshold`, and print the result.

```starter
# your code here
```

```expected
[11.   7.5 11.   7.5]
```

```tests
import numpy as np
result2 = above_cutoff(np.array([12.0, 11.4, 14.2, 10.7]), 12.7)
assert list(result2) == [14.2]
```

```solution
import numpy as np


def above_cutoff(concentrations, threshold):
    return concentrations[concentrations > threshold]


print(above_cutoff(np.array([11.0, 7.5, 11.0, 7.5, 2.9]), 3.9))
```

---
id: intro_pfs_practice.functions_intermed6
type: code
title: Packaging a threshold filter into a reusable function (amplitudes)
teaches: functions_intermed
requires: functions_basic, conditionals, numpy_1d_vectorized_indexing
---
A lab wants a reusable way to filter out-of-range amplitudes from any array handed to it. Import `numpy` under its conventional alias `np`. Define a function named `above_cutoff` that takes two parameters, `amplitudes` and `threshold`, and returns just the entries of `amplitudes` that are greater than `threshold`, with no explicit loop. Call `above_cutoff`, passing the array built from the list `[3.5, 9.7, 8.6, 10.4, 2.3]` as `amplitudes` and `3.9` as `threshold`, and print the result.

```starter
# your code here
```

```expected
[ 9.7  8.6 10.4]
```

```tests
import numpy as np
result2 = above_cutoff(np.array([13.9, 9.4, 10.7, 2.3]), 6.9)
assert list(result2) == [13.9, 9.4, 10.7]
```

```solution
import numpy as np


def above_cutoff(amplitudes, threshold):
    return amplitudes[amplitudes > threshold]


print(above_cutoff(np.array([3.5, 9.7, 8.6, 10.4, 2.3]), 3.9))
```

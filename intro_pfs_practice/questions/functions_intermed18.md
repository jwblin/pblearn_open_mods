---
id: intro_pfs_practice.functions_intermed18
type: code
title: Packaging a sentinel-aware mean into a reusable function (amplitudes)
teaches: functions_intermed
requires: functions_basic, conditionals, numpy_1d_vectorized_indexing
---
A field dataset of amplitudes marks a failed measurement with a fixed sentinel value rather than leaving it blank. Import `numpy` under its conventional alias `np`. Define a function named `valid_mean` that takes two parameters, `amplitudes` and `sentinel`, and returns the mean of just the entries of `amplitudes` that aren't equal to `sentinel`, with no explicit loop. Call `valid_mean`, passing the array built from the list `[4.5, -999, 9.7, -999, 7.7]` as `amplitudes` and `-999` as `sentinel`, and print the result.

```starter
# your code here
```

```expected
7.3
```

```tests
import numpy as np
result2 = valid_mean(np.array([8.0, -999, 14.1]), -999)
assert abs(result2 - 11.05) < 1e-9
```

```solution
import numpy as np


def valid_mean(amplitudes, sentinel):
    valid = amplitudes[amplitudes != sentinel]
    return valid.mean()


print(valid_mean(np.array([4.5, -999, 9.7, -999, 7.7]), -999))
```

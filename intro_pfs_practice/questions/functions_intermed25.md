---
id: intro_pfs_practice.functions_intermed25
type: code
title: Packaging a sentinel-aware mean into a reusable function (amplitudes)
teaches: functions_intermed
requires: functions_basic, conditionals, numpy_1d_vectorized_indexing
---
A field dataset of amplitudes marks a failed measurement with a fixed sentinel value rather than leaving it blank. Import `numpy` under its conventional alias `np`. Define a function named `valid_mean` that takes two parameters, `amplitudes` and `sentinel`, and returns the mean of just the entries of `amplitudes` that aren't equal to `sentinel`, with no explicit loop. Call `valid_mean`, passing the array built from the list `[6.4, -999, 10.5, -999, 8.8]` as `amplitudes` and `-999` as `sentinel`, and print the result.

```starter
# your code here
```

```expected
8.566666666666666
```

```tests
import numpy as np
result2 = valid_mean(np.array([4.1, -999, 6.7]), -999)
assert abs(result2 - 5.4) < 1e-9
```

```solution
import numpy as np


def valid_mean(amplitudes, sentinel):
    valid = amplitudes[amplitudes != sentinel]
    return valid.mean()


print(valid_mean(np.array([6.4, -999, 10.5, -999, 8.8]), -999))
```

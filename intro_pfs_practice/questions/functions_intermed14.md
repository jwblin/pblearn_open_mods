---
id: intro_pfs_practice.functions_intermed14
type: code
title: Packaging a sentinel-aware mean into a reusable function (pressures)
teaches: functions_intermed
requires: functions_basic, conditionals, numpy_1d_vectorized_indexing
---
A field dataset of pressures marks a failed measurement with a fixed sentinel value rather than leaving it blank. Import `numpy` under its conventional alias `np`. Define a function named `valid_mean` that takes two parameters, `pressures` and `sentinel`, and returns the mean of just the entries of `pressures` that aren't equal to `sentinel`, with no explicit loop. Call `valid_mean`, passing the array built from the list `[11.9, -999, 11.3, -999, 12.6]` as `pressures` and `-999` as `sentinel`, and print the result.

```starter
# your code here
```

```expected
11.933333333333335
```

```tests
import numpy as np
result2 = valid_mean(np.array([1.5, -999, 9.6]), -999)
assert abs(result2 - 5.55) < 1e-9
```

```solution
import numpy as np


def valid_mean(pressures, sentinel):
    valid = pressures[pressures != sentinel]
    return valid.mean()


print(valid_mean(np.array([11.9, -999, 11.3, -999, 12.6]), -999))
```

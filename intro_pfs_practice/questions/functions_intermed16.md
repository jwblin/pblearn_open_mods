---
id: intro_pfs_practice.functions_intermed16
type: code
title: Packaging a sentinel-aware mean into a reusable function (depths)
teaches: functions_intermed
requires: functions_basic, conditionals, numpy_1d_vectorized_indexing
---
A field dataset of depths marks a failed measurement with a fixed sentinel value rather than leaving it blank. Import `numpy` under its conventional alias `np`. Define a function named `valid_mean` that takes two parameters, `depths` and `sentinel`, and returns the mean of just the entries of `depths` that aren't equal to `sentinel`, with no explicit loop. Call `valid_mean`, passing the array built from the list `[6.6, -999, 12.4, -999, 6.4]` as `depths` and `-999` as `sentinel`, and print the result.

```starter
# your code here
```

```expected
8.466666666666667
```

```tests
import numpy as np
result2 = valid_mean(np.array([3.8, -999, 4.0]), -999)
assert abs(result2 - 3.9) < 1e-9
```

```solution
import numpy as np


def valid_mean(depths, sentinel):
    valid = depths[depths != sentinel]
    return valid.mean()


print(valid_mean(np.array([6.6, -999, 12.4, -999, 6.4]), -999))
```

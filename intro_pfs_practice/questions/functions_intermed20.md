---
id: intro_pfs_practice.functions_intermed20
type: code
title: Packaging a sentinel-aware mean into a reusable function (readings)
teaches: functions_intermed
requires: functions_basic, conditionals, numpy_1d_vectorized_indexing
---
A field dataset of readings marks a failed measurement with a fixed sentinel value rather than leaving it blank. Import `numpy` under its conventional alias `np`. Define a function named `valid_mean` that takes two parameters, `readings` and `sentinel`, and returns the mean of just the entries of `readings` that aren't equal to `sentinel`, with no explicit loop. Call `valid_mean`, passing the array built from the list `[7.6, -999, 1.1, -999, 1.0]` as `readings` and `-999` as `sentinel`, and print the result.

```starter
# your code here
```

```expected
3.233333333333333
```

```tests
import numpy as np
result2 = valid_mean(np.array([6.3, -999, 11.6]), -999)
assert abs(result2 - 8.95) < 1e-9
```

```solution
import numpy as np


def valid_mean(readings, sentinel):
    valid = readings[readings != sentinel]
    return valid.mean()


print(valid_mean(np.array([7.6, -999, 1.1, -999, 1.0]), -999))
```

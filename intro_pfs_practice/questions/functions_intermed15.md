---
id: intro_pfs_practice.functions_intermed15
type: code
title: Packaging a sentinel-aware mean into a reusable function (voltages)
teaches: functions_intermed
requires: functions_basic, conditionals, numpy_1d_vectorized_indexing
---
A field dataset of voltages marks a failed measurement with a fixed sentinel value rather than leaving it blank. Import `numpy` under its conventional alias `np`. Define a function named `valid_mean` that takes two parameters, `voltages` and `sentinel`, and returns the mean of just the entries of `voltages` that aren't equal to `sentinel`, with no explicit loop. Call `valid_mean`, passing the array built from the list `[13.5, -999, 4.6, -999, 3.8]` as `voltages` and `-999` as `sentinel`, and print the result.

```starter
# your code here
```

```expected
7.300000000000001
```

```tests
import numpy as np
result2 = valid_mean(np.array([12.4, -999, 6.1]), -999)
assert abs(result2 - 9.25) < 1e-9
```

```solution
import numpy as np


def valid_mean(voltages, sentinel):
    valid = voltages[voltages != sentinel]
    return valid.mean()


print(valid_mean(np.array([13.5, -999, 4.6, -999, 3.8]), -999))
```

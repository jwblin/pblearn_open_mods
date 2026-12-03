---
id: intro_pfs_practice.functions_intermed24
type: code
title: Packaging a sentinel-aware mean into a reusable function (concentrations)
teaches: functions_intermed
requires: functions_basic, conditionals, numpy_1d_vectorized_indexing
---
A field dataset of concentrations marks a failed measurement with a fixed sentinel value rather than leaving it blank. Import `numpy` under its conventional alias `np`. Define a function named `valid_mean` that takes two parameters, `concentrations` and `sentinel`, and returns the mean of just the entries of `concentrations` that aren't equal to `sentinel`, with no explicit loop. Call `valid_mean`, passing the array built from the list `[14.2, -999, 10.4, -999, 8.3]` as `concentrations` and `-999` as `sentinel`, and print the result.

```starter
# your code here
```

```expected
10.966666666666669
```

```tests
import numpy as np
result2 = valid_mean(np.array([13.0, -999, 5.3]), -999)
assert abs(result2 - 9.15) < 1e-9
```

```solution
import numpy as np


def valid_mean(concentrations, sentinel):
    valid = concentrations[concentrations != sentinel]
    return valid.mean()


print(valid_mean(np.array([14.2, -999, 10.4, -999, 8.3]), -999))
```

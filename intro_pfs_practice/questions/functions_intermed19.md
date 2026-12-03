---
id: intro_pfs_practice.functions_intermed19
type: code
title: Packaging a sentinel-aware mean into a reusable function (flows)
teaches: functions_intermed
requires: functions_basic, conditionals, numpy_1d_vectorized_indexing
---
A field dataset of flows marks a failed measurement with a fixed sentinel value rather than leaving it blank. Import `numpy` under its conventional alias `np`. Define a function named `valid_mean` that takes two parameters, `flows` and `sentinel`, and returns the mean of just the entries of `flows` that aren't equal to `sentinel`, with no explicit loop. Call `valid_mean`, passing the array built from the list `[4.9, -999, 3.5, -999, 1.5]` as `flows` and `-999` as `sentinel`, and print the result.

```starter
# your code here
```

```expected
3.3000000000000003
```

```tests
import numpy as np
result2 = valid_mean(np.array([7.8, -999, 5.2]), -999)
assert abs(result2 - 6.5) < 1e-9
```

```solution
import numpy as np


def valid_mean(flows, sentinel):
    valid = flows[flows != sentinel]
    return valid.mean()


print(valid_mean(np.array([4.9, -999, 3.5, -999, 1.5]), -999))
```

---
id: intro_pfs_practice.data_cleaning10
type: code
title: Selecting only the valid readings from an ozone-column log
teaches: data_cleaning
requires: numpy_1d_vectorized_indexing
---
An ozone monitor logs a reading of `-999` whenever it fails to take a
real measurement, over `5` readings: `[310, -999, 295, -999, 305]`.
Import `numpy` under its conventional alias `np`. Assign `ozone` the
array built from that list. Print only the entries that aren't the
sentinel value `-999`, with no explicit loop.

```starter
# your code here
```

```expected
[310 295 305]
```

```solution
import numpy as np

ozone = np.array([310, -999, 295, -999, 305])
valid = ozone[ozone != -999]
print(valid)
```

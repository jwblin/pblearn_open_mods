---
id: intro_pfs_practice.data_cleaning6
type: code
title: Selecting only the valid readings from a cave-temperature log
teaches: data_cleaning
requires: numpy_1d_vectorized_indexing
---
A cave-temperature probe logs a reading of `-999` whenever it fails to
take a real measurement, over `5` readings: `[14.0, -999, 16.5, -999,
15.0]`. Import `numpy` under its conventional alias `np`. Assign
`cave_temp` the array built from that list. Print only the entries that
aren't the sentinel value `-999`, with no explicit loop.

```starter
# your code here
```

```expected
[14.  16.5 15. ]
```

```solution
import numpy as np

cave_temp = np.array([14.0, -999, 16.5, -999, 15.0])
valid = cave_temp[cave_temp != -999]
print(valid)
```

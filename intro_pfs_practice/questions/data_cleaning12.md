---
id: intro_pfs_practice.data_cleaning12
type: code
title: Replacing a sentinel value in place in a particulate-matter log
teaches: data_cleaning
requires: numpy_1d_vectorized_indexing
---
A particulate sensor records `5` readings, logging `-999` whenever it
fails to take a real measurement: `[12.0, -999, 18.5, -999, 15.0]`.
Import `numpy` under its conventional alias `np`. Assign `pm25` the
array built from that list. Replace every `-999` entry with `0`, in
place, with no explicit loop, then print `pm25`.

```starter
# your code here
```

```expected
[12.   0.  18.5  0.  15. ]
```

```solution
import numpy as np

pm25 = np.array([12.0, -999, 18.5, -999, 15.0])
pm25[pm25 == -999] = 0
print(pm25)
```

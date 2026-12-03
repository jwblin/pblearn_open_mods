---
id: intro_pfs_practice.data_cleaning13
type: code
title: Replacing a sentinel value in place in a lake-level log
teaches: data_cleaning
requires: numpy_1d_vectorized_indexing
---
A lake-level gauge records `5` readings, logging `-999` whenever it
fails to take a real measurement: `[102.3, -999, 101.8, -999, 103.0]`.
Import `numpy` under its conventional alias `np`. Assign `lake_level`
the array built from that list. Replace every `-999` entry with `0`, in
place, with no explicit loop, then print `lake_level`.

```starter
# your code here
```

```expected
[102.3   0.  101.8   0.  103. ]
```

```solution
import numpy as np

lake_level = np.array([102.3, -999, 101.8, -999, 103.0])
lake_level[lake_level == -999] = 0
print(lake_level)
```

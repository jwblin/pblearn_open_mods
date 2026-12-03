---
id: intro_pfs_practice.data_cleaning4
type: code
title: Counting missing readings across a whole respiration-rate grid
teaches: data_cleaning
requires: numpy_2d_vectorized_indexing
---
A respiration monitor array logs a reading of `-999` whenever a channel
fails to take a real measurement, across a `2`-row, `3`-column grid:
`[[16, -999, 18], [-999, 15, 17]]`. Import `numpy` under its
conventional alias `np`. Assign `resp_grid` the array built from that
nested list. Print how many entries across the whole grid equal `-999`,
with no explicit loop.

```starter
# your code here
```

```expected
2
```

```solution
import numpy as np

resp_grid = np.array([[16, -999, 18], [-999, 15, 17]])
mask = resp_grid == -999
print(mask.sum())
```

---
id: intro_pfs_practice.data_cleaning37
type: code
title: Zeroing out-of-range readings with nested for loops in a flux grid
teaches: data_cleaning
requires: numpy_2d_indexing
---
Solar flux can never physically read below `0`; a negative reading in
the logged grid means the sensor glitched, not a real measurement. A
`2`-row, `3`-column grid records: `[[1361.0, -1, 1358.0], [1340.0,
1345.0, -1]]`. Import `numpy` under its conventional alias `np`. Assign
`flux_grid` the array built from that nested list. Using nested `for`
loops over the grid's rows and columns (not boolean-mask assignment this
time), replace every negative entry with `0`, in place, then print
`flux_grid`.

```starter
# your code here
```

```expected
[[1361.    0. 1358.]
 [1340. 1345.    0.]]
```

```solution
import numpy as np

flux_grid = np.array([[1361.0, -1, 1358.0], [1340.0, 1345.0, -1]])

for i in range(flux_grid.shape[0]):
    for j in range(flux_grid.shape[1]):
        if flux_grid[i, j] < 0:
            flux_grid[i, j] = 0

print(flux_grid)
```

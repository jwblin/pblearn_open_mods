---
id: intro_pfs_practice.data_cleaning38
type: code
title: Zeroing out-of-range readings with nested for loops in a sap-flow grid
teaches: data_cleaning
requires: numpy_2d_indexing
---
Sap flow can never physically read below `0`; a negative reading in the
logged grid means the sensor glitched, not a real measurement. A
`2`-row, `3`-column grid records: `[[4.2, -1, 3.8], [4.0, 3.9, -1]]`.
Import `numpy` under its conventional alias `np`. Assign `sap_grid` the
array built from that nested list. Using nested `for` loops over the
grid's rows and columns (not boolean-mask assignment this time), replace
every negative entry with `0`, in place, then print `sap_grid`.

```starter
# your code here
```

```expected
[[4.2 0.  3.8]
 [4.  3.9 0. ]]
```

```solution
import numpy as np

sap_grid = np.array([[4.2, -1, 3.8], [4.0, 3.9, -1]])

for i in range(sap_grid.shape[0]):
    for j in range(sap_grid.shape[1]):
        if sap_grid[i, j] < 0:
            sap_grid[i, j] = 0

print(sap_grid)
```

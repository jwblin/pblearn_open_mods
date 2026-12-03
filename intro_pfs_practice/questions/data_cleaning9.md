---
id: intro_pfs_practice.data_cleaning9
type: code
title: Selecting only the valid readings from a crop-canopy grid
teaches: data_cleaning
requires: numpy_2d_vectorized_indexing
---
A canopy sensor array logs a reading of `-999` whenever a channel fails
to take a real measurement, across a `2`-row, `3`-column grid: `[[20,
-999, 55], [18, 30, -999]]`. Import `numpy` under its conventional alias
`np`. Assign `canopy_grid` the array built from that nested list. Print
only the entries that aren't the sentinel value `-999`, with no explicit
loop. (Boolean-mask indexing a 2-D array always returns a flat, 1-D
result.)

```starter
# your code here
```

```expected
[20 55 18 30]
```

```solution
import numpy as np

canopy_grid = np.array([[20, -999, 55], [18, 30, -999]])
valid = canopy_grid[canopy_grid != -999]
print(valid)
```

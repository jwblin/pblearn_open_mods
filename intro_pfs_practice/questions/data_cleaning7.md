---
id: intro_pfs_practice.data_cleaning7
type: code
title: Selecting only the valid readings from a tidal-gauge grid
teaches: data_cleaning
requires: numpy_2d_vectorized_indexing
---
A tidal-gauge array logs a reading of `-999` whenever a channel fails to
take a real measurement, across a `2`-row, `3`-column grid: `[[1.2,
-999, 2.1], [0.8, -999, 1.5]]`. Import `numpy` under its conventional
alias `np`. Assign `tide_grid` the array built from that nested list.
Print only the entries that aren't the sentinel value `-999`, with no
explicit loop. (Boolean-mask indexing a 2-D array always returns a flat,
1-D result.)

```starter
# your code here
```

```expected
[1.2 2.1 0.8 1.5]
```

```solution
import numpy as np

tide_grid = np.array([[1.2, -999, 2.1], [0.8, -999, 1.5]])
valid = tide_grid[tide_grid != -999]
print(valid)
```

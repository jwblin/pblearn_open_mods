---
id: intro_pfs_practice.data_cleaning22
type: code
title: Filling a 2-D grid's sentinel values with the mean in a yield grid
teaches: data_cleaning
requires: numpy_2d_vectorized_indexing
---
A reactor-yield array logs a reading of `-999` whenever a channel fails
to take a real measurement, across a `2`-row, `3`-column grid: `[[70.0,
-999, 68.0], [72.0, -999, 66.0]]`. Import `numpy` under its conventional
alias `np`. Assign `yield_grid` the array built from that nested list.
Replace every `-999` entry with the mean of the other (valid) readings,
in place, with no explicit loop, then print `yield_grid`.

```starter
# your code here
```

```expected
[[70. 69. 68.]
 [72. 69. 66.]]
```

```solution
import numpy as np

yield_grid = np.array([[70.0, -999, 68.0], [72.0, -999, 66.0]])
valid_mask = yield_grid != -999
mean_valid = yield_grid[valid_mask].mean()
yield_grid[~valid_mask] = mean_valid
print(yield_grid)
```

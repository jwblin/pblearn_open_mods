---
id: intro_pfs_practice.data_cleaning20
type: code
title: Filling a 2-D grid's sentinel values with the mean in a torque grid
teaches: data_cleaning
requires: numpy_2d_vectorized_indexing
---
A torque-sensor array logs a reading of `-999` whenever a channel fails
to take a real measurement, across a `2`-row, `3`-column grid: `[[12.0,
-999, 16.0], [14.0, -999, 10.0]]`. Import `numpy` under its conventional
alias `np`. Assign `torque_grid` the array built from that nested list.
Replace every `-999` entry with the mean of the other (valid) readings,
in place, with no explicit loop, then print `torque_grid`.

```starter
# your code here
```

```expected
[[12. 13. 16.]
 [14. 13. 10.]]
```

```solution
import numpy as np

torque_grid = np.array([[12.0, -999, 16.0], [14.0, -999, 10.0]])
valid_mask = torque_grid != -999
mean_valid = torque_grid[valid_mask].mean()
torque_grid[~valid_mask] = mean_valid
print(torque_grid)
```

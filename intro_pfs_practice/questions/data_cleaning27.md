---
id: intro_pfs_practice.data_cleaning27
type: code
title: Counting missing readings across a whole magnetometer grid
teaches: data_cleaning
requires: numpy_2d_indexing
---
A magnetometer array logs a reading of `-999` whenever a channel fails
to take a real measurement, across a `2`-row, `3`-column grid: `[[12,
-999, 15], [-999, 18, -999]]`. Import `numpy` under its conventional
alias `np`. Assign `mag_grid` the array built from that nested list.
Using nested `for` loops (not a boolean mask this time), count how many
entries across the whole grid equal `-999`, and print the count.

```starter
# your code here
```

```expected
3
```

```solution
import numpy as np

mag_grid = np.array([[12, -999, 15], [-999, 18, -999]])

total_missing = 0
for i in range(mag_grid.shape[0]):
    for j in range(mag_grid.shape[1]):
        if mag_grid[i, j] == -999:
            total_missing += 1

print(total_missing)
```

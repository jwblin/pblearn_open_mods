---
id: intro_pfs_practice.data_cleaning26
type: code
title: Counting missing readings across a whole oxygen-saturation grid
teaches: data_cleaning
requires: numpy_2d_indexing
---
An oxygen-saturation sensor array logs a reading of `-999` whenever a
channel fails to take a real measurement, across a `2`-row, `3`-column
grid: `[[96, -999, 94], [-999, -999, 95]]`. Import `numpy` under its
conventional alias `np`. Assign `o2_grid` the array built from that
nested list. Using nested `for` loops (not a boolean mask this time),
count how many entries across the whole grid equal `-999`, and print the
count.

```starter
# your code here
```

```expected
3
```

```solution
import numpy as np

o2_grid = np.array([[96, -999, 94], [-999, -999, 95]])

total_missing = 0
for i in range(o2_grid.shape[0]):
    for j in range(o2_grid.shape[1]):
        if o2_grid[i, j] == -999:
            total_missing += 1

print(total_missing)
```

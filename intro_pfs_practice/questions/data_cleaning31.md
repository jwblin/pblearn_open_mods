---
id: intro_pfs_practice.data_cleaning31
type: code
title: Counting missing readings per row in a battery-cell grid
teaches: data_cleaning
requires: numpy_2d_indexing
---
A multi-channel battery-cell recorder logs a reading of `-999` whenever
a channel fails to take a real measurement, across a `3`-row, `3`-column
grid: `[[3.7, -999, 3.6], [-999, -999, 3.8], [3.9, 3.7, 3.6]]`. Import
`numpy` under its conventional alias `np`. Assign `cell_grid` the array
built from that nested list. Using nested `for` loops, count how many
`-999` entries each row has; build an array holding one count per row,
in row order, and print it.

```starter
# your code here
```

```expected
[1 2 0]
```

```solution
import numpy as np

cell_grid = np.array([[3.7, -999, 3.6], [-999, -999, 3.8], [3.9, 3.7, 3.6]])

missing_per_row = []
for i in range(cell_grid.shape[0]):
    count = 0
    for j in range(cell_grid.shape[1]):
        if cell_grid[i, j] == -999:
            count += 1
    missing_per_row.append(count)

missing_counts = np.array(missing_per_row)
print(missing_counts)
```

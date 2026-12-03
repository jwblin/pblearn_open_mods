---
id: intro_pfs_practice.data_cleaning43
type: code
title: Filling a grid's sentinel values with a manually-accumulated mean in a tremor grid
teaches: data_cleaning
requires: numpy_2d_indexing
---
A tremor-sensor array logs a reading of `-999` whenever a channel fails
to take a real measurement, across a `2`-row, `3`-column grid: `[[0.5,
-999, 0.8], [0.6, -999, 0.4]]`. Import `numpy` under its conventional
alias `np`. Assign `tremor_mean_grid` the array built from that nested
list. Using nested `for` loops (not a boolean mask this time), replace
every `-999` entry with the mean of the other (valid) readings, in
place, then print `tremor_mean_grid`.

```starter
# your code here
```

```expected
[[0.5   0.575 0.8  ]
 [0.6   0.575 0.4  ]]
```

```solution
import numpy as np

tremor_mean_grid = np.array([[0.5, -999, 0.8], [0.6, -999, 0.4]])

total = 0.0
valid_count = 0
for i in range(tremor_mean_grid.shape[0]):
    for j in range(tremor_mean_grid.shape[1]):
        if tremor_mean_grid[i, j] != -999:
            total += tremor_mean_grid[i, j]
            valid_count += 1

mean_valid = total / valid_count

for i in range(tremor_mean_grid.shape[0]):
    for j in range(tremor_mean_grid.shape[1]):
        if tremor_mean_grid[i, j] == -999:
            tremor_mean_grid[i, j] = mean_valid

print(tremor_mean_grid)
```

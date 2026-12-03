---
id: intro_pfs_practice.data_cleaning42
type: code
title: Filling a grid's sentinel values with a manually-accumulated mean in a yield grid
teaches: data_cleaning
requires: numpy_2d_indexing
---
A yield-sensor array logs a reading of `-999` whenever a channel fails
to take a real measurement, across a `2`-row, `3`-column grid: `[[70.0,
-999, 68.0], [72.0, -999, 66.0]]`. Import `numpy` under its conventional
alias `np`. Assign `yield_mean_grid` the array built from that nested
list. Using nested `for` loops (not a boolean mask this time), replace
every `-999` entry with the mean of the other (valid) readings, in
place, then print `yield_mean_grid`.

```starter
# your code here
```

```expected
[[70. 69. 68.]
 [72. 69. 66.]]
```

```solution
import numpy as np

yield_mean_grid = np.array([[70.0, -999, 68.0], [72.0, -999, 66.0]])

total = 0.0
valid_count = 0
for i in range(yield_mean_grid.shape[0]):
    for j in range(yield_mean_grid.shape[1]):
        if yield_mean_grid[i, j] != -999:
            total += yield_mean_grid[i, j]
            valid_count += 1

mean_valid = total / valid_count

for i in range(yield_mean_grid.shape[0]):
    for j in range(yield_mean_grid.shape[1]):
        if yield_mean_grid[i, j] == -999:
            yield_mean_grid[i, j] = mean_valid

print(yield_mean_grid)
```

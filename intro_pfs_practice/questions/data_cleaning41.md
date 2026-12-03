---
id: intro_pfs_practice.data_cleaning41
type: code
title: Filling a grid's sentinel values with a manually-accumulated mean in a hardness grid
teaches: data_cleaning
requires: numpy_2d_indexing
---
A hardness-tester array logs a reading of `-999` whenever a channel
fails to take a real measurement, across a `2`-row, `3`-column grid:
`[[180.0, -999, 200.0], [190.0, -999, 210.0]]`. Import `numpy` under its
conventional alias `np`. Assign `hardness_grid` the array built from
that nested list. Using nested `for` loops (not a boolean mask this
time), replace every `-999` entry with the mean of the other (valid)
readings, in place, then print `hardness_grid`.

```starter
# your code here
```

```expected
[[180. 195. 200.]
 [190. 195. 210.]]
```

```solution
import numpy as np

hardness_grid = np.array([[180.0, -999, 200.0], [190.0, -999, 210.0]])

total = 0.0
valid_count = 0
for i in range(hardness_grid.shape[0]):
    for j in range(hardness_grid.shape[1]):
        if hardness_grid[i, j] != -999:
            total += hardness_grid[i, j]
            valid_count += 1

mean_valid = total / valid_count

for i in range(hardness_grid.shape[0]):
    for j in range(hardness_grid.shape[1]):
        if hardness_grid[i, j] == -999:
            hardness_grid[i, j] = mean_valid

print(hardness_grid)
```

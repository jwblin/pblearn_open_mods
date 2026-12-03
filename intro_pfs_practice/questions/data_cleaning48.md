---
id: intro_pfs_practice.data_cleaning48
type: code
title: Selecting only the valid grid readings with nested for loops in a radon grid
teaches: data_cleaning
requires: numpy_2d_indexing
---
A radon-sensor array logs a reading of `-999` whenever a channel fails
to take a real measurement, across a `2`-row, `3`-column grid: `[[2.1,
-999, 3.5], [-999, 1.8, 4.1]]`. Import `numpy` under its conventional
alias `np`. Assign `radon_grid` the array built from that nested list.
Using nested `for` loops (not boolean-mask indexing this time), build
and print an array holding only the entries that aren't the sentinel
value `-999`.

```starter
# your code here
```

```expected
[2.1 3.5 1.8 4.1]
```

```solution
import numpy as np

radon_grid = np.array([[2.1, -999, 3.5], [-999, 1.8, 4.1]])

valid_list = []
for i in range(radon_grid.shape[0]):
    for j in range(radon_grid.shape[1]):
        if radon_grid[i, j] != -999:
            valid_list.append(radon_grid[i, j])

print(np.array(valid_list))
```

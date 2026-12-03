---
id: intro_pfs_practice.data_cleaning46
type: code
title: Selecting only the valid grid readings with nested for loops in a flow grid
teaches: data_cleaning
requires: numpy_2d_indexing
---
A flow-sensor array logs a reading of `-999` whenever a channel fails to
take a real measurement, across a `2`-row, `3`-column grid: `[[2.0,
-999, 3.0], [-999, 1.0, 4.0]]`. Import `numpy` under its conventional
alias `np`. Assign `flow_grid` the array built from that nested list.
Using nested `for` loops (not boolean-mask indexing this time), build
and print an array holding only the entries that aren't the sentinel
value `-999`.

```starter
# your code here
```

```expected
[2. 3. 1. 4.]
```

```solution
import numpy as np

flow_grid = np.array([[2.0, -999, 3.0], [-999, 1.0, 4.0]])

valid_list = []
for i in range(flow_grid.shape[0]):
    for j in range(flow_grid.shape[1]):
        if flow_grid[i, j] != -999:
            valid_list.append(flow_grid[i, j])

print(np.array(valid_list))
```

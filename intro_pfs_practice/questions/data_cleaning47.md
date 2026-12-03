---
id: intro_pfs_practice.data_cleaning47
type: code
title: Selecting only the valid grid readings with nested for loops in a torque grid
teaches: data_cleaning
requires: numpy_2d_indexing
---
A torque-sensor array logs a reading of `-999` whenever a channel fails
to take a real measurement, across a `2`-row, `3`-column grid: `[[5.0,
-999, 6.0], [-999, 7.0, 8.0]]`. Import `numpy` under its conventional
alias `np`. Assign `torque_valid_grid` the array built from that nested
list. Using nested `for` loops (not boolean-mask indexing this time),
build and print an array holding only the entries that aren't the
sentinel value `-999`.

```starter
# your code here
```

```expected
[5. 6. 7. 8.]
```

```solution
import numpy as np

torque_valid_grid = np.array([[5.0, -999, 6.0], [-999, 7.0, 8.0]])

valid_list = []
for i in range(torque_valid_grid.shape[0]):
    for j in range(torque_valid_grid.shape[1]):
        if torque_valid_grid[i, j] != -999:
            valid_list.append(torque_valid_grid[i, j])

print(np.array(valid_list))
```

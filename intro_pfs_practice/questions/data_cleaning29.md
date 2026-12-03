---
id: intro_pfs_practice.data_cleaning29
type: code
title: Counting missing readings per row in a crop-moisture grid
teaches: data_cleaning
requires: numpy_2d_indexing
---
A multi-channel soil-moisture recorder logs a reading of `-999` whenever
a channel fails to take a real measurement, across a `3`-row, `3`-column
grid: `[[22.0, -999, 18.0], [-999, -999, 20.0], [19.0, 21.0, 17.0]]`.
Import `numpy` under its conventional alias `np`. Assign `moisture_grid`
the array built from that nested list. Using nested `for` loops, count
how many `-999` entries each row has; build an array holding one count
per row, in row order, and print it.

```starter
# your code here
```

```expected
[1 2 0]
```

```solution
import numpy as np

moisture_grid = np.array([[22.0, -999, 18.0], [-999, -999, 20.0], [19.0, 21.0, 17.0]])

missing_per_row = []
for i in range(moisture_grid.shape[0]):
    count = 0
    for j in range(moisture_grid.shape[1]):
        if moisture_grid[i, j] == -999:
            count += 1
    missing_per_row.append(count)

missing_counts = np.array(missing_per_row)
print(missing_counts)
```

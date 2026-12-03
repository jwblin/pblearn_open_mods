---
id: intro_pfs_practice.data_cleaning2
type: code
title: Counting missing readings across a whole wind-speed grid
teaches: data_cleaning
requires: numpy_2d_vectorized_indexing
---
A wind-speed sensor array logs a reading of `-999` whenever a channel
fails to take a real measurement, across a `2`-row, `3`-column grid:
`[[5, -999, 8], [12, -999, 6]]`. Import `numpy` under its conventional
alias `np`. Assign `wind_grid` the array built from that nested list.
Print how many entries across the whole grid equal `-999`, with no
explicit loop.

```starter
# your code here
```

```expected
2
```

```solution
import numpy as np

wind_grid = np.array([[5, -999, 8], [12, -999, 6]])
mask = wind_grid == -999
print(mask.sum())
```

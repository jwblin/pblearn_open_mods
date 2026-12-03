---
id: intro_pfs_practice.numpy_2d_indexing29
type: code
title: Totaling every reading in a rainfall grid with a loop
teaches: numpy_2d_indexing
requires: numpy_2d_arrays, for_nested_loops
---
A hydrologist records rainfall (in mm) from `3` gauge pairs, each
logging `2` readings: `[[12, 15], [18, 13], [16, 14]]`. Import `numpy`
under its conventional alias `np`. Assign `rainfall_grid` the array
built from that nested list. Using a nested for loop, add up every
reading in the grid and print the total.

```starter
# your code here
```

```expected
88
```

```solution
import numpy as np

rainfall_grid = np.array([[12, 15], [18, 13], [16, 14]])
total = 0
for i in range(len(rainfall_grid)):
    for j in range(len(rainfall_grid[i])):
        total += rainfall_grid[i, j]
print(total)
```

```learn_more
For more information on two-dimensional NumPy array indexing,
see Sections 7.2.1-7.2.3 and 7.2.5 in Lin et al. (2022), *An
Introduction to Python Programming for Scientists and
Engineers.*
```

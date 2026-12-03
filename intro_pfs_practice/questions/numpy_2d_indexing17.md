---
id: intro_pfs_practice.numpy_2d_indexing17
type: code
title: Selecting a sub-grid of blast-vibration readings
teaches: numpy_2d_indexing
requires: numpy_2d_arrays
---
A mining engineer records blast vibration (in mm/s) from `4` sensors
across `4` blast events, arranging readings one row per sensor and one
column per event: `[[2.1, 3.4, 2.8, 1.9], [3.0, 3.6, 3.1, 2.2], [1.8,
2.0, 2.4, 1.5], [2.6, 3.2, 2.9, 2.0]]`. Import `numpy` under its
conventional alias `np`. Assign `blast_grid` the array built from that
nested list, then print just the middle rows' readings from the middle
columns.

```starter
# your code here
```

```expected
[[3.6 3.1]
 [2.  2.4]]
```

```solution
import numpy as np

blast_grid = np.array([[2.1, 3.4, 2.8, 1.9], [3.0, 3.6, 3.1, 2.2], [1.8, 2.0, 2.4, 1.5], [2.6, 3.2, 2.9, 2.0]])
print(blast_grid[1:3, 1:3])
```

```learn_more
For more information on two-dimensional NumPy array indexing,
see Sections 7.2.1-7.2.3 and 7.2.5 in Lin et al. (2022), *An
Introduction to Python Programming for Scientists and
Engineers.*
```

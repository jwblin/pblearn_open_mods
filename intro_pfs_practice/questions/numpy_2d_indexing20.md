---
id: intro_pfs_practice.numpy_2d_indexing20
type: code
title: Selecting a sub-grid of glacier-thickness readings
teaches: numpy_2d_indexing
requires: numpy_2d_arrays
---
A glaciologist measures ice thickness (in meters) at a `4` by `4` grid
of survey points on a glacier: `[[120, 134, 128, 119], [130, 136, 131,
122], [118, 120, 124, 115], [126, 132, 129, 120]]`. Import `numpy` under
its conventional alias `np`. Assign `glacier_grid` the array built from
that nested list, then print just the middle rows' readings from the
middle columns.

```starter
# your code here
```

```expected
[[136 131]
 [120 124]]
```

```solution
import numpy as np

glacier_grid = np.array([[120, 134, 128, 119], [130, 136, 131, 122], [118, 120, 124, 115], [126, 132, 129, 120]])
print(glacier_grid[1:3, 1:3])
```

```learn_more
For more information on two-dimensional NumPy array indexing,
see Sections 7.2.1-7.2.3 and 7.2.5 in Lin et al. (2022), *An
Introduction to Python Programming for Scientists and
Engineers.*
```

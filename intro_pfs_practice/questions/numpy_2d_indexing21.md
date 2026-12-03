---
id: intro_pfs_practice.numpy_2d_indexing21
type: code
title: Selecting a sub-grid of crop-yield readings
teaches: numpy_2d_indexing
requires: numpy_2d_arrays
---
An agronomist records crop yield (in bushels per acre) across `4` plots
and `4` fertilizer treatments, arranging readings one row per plot and
one column per treatment: `[[40, 55, 48, 42], [52, 58, 50, 45], [38, 44,
41, 39], [50, 56, 49, 47]]`. Import `numpy` under its conventional alias
`np`. Assign `crop_yield_grid` the array built from that nested list,
then print just the middle rows' readings from the middle columns.

```starter
# your code here
```

```expected
[[58 50]
 [44 41]]
```

```solution
import numpy as np

crop_yield_grid = np.array([[40, 55, 48, 42], [52, 58, 50, 45], [38, 44, 41, 39], [50, 56, 49, 47]])
print(crop_yield_grid[1:3, 1:3])
```

```learn_more
For more information on two-dimensional NumPy array indexing,
see Sections 7.2.1-7.2.3 and 7.2.5 in Lin et al. (2022), *An
Introduction to Python Programming for Scientists and
Engineers.*
```

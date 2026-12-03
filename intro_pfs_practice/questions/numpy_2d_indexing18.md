---
id: intro_pfs_practice.numpy_2d_indexing18
type: code
title: Selecting a sub-grid of catalyst-activity readings
teaches: numpy_2d_indexing
requires: numpy_2d_arrays
---
A chemist tracks catalyst activity (in mmol/min) across `4` catalyst
batches and `4` temperatures, arranging readings one row per batch and
one column per temperature: `[[10, 20, 30, 40], [12, 22, 32, 42], [11,
21, 31, 41], [13, 23, 33, 43]]`. Import `numpy` under its conventional
alias `np`. Assign `catalyst_grid` the array built from that nested
list, then print just the middle rows' readings from the middle columns.

```starter
# your code here
```

```expected
[[22 32]
 [21 31]]
```

```solution
import numpy as np

catalyst_grid = np.array([[10, 20, 30, 40], [12, 22, 32, 42], [11, 21, 31, 41], [13, 23, 33, 43]])
print(catalyst_grid[1:3, 1:3])
```

```learn_more
For more information on two-dimensional NumPy array indexing,
see Sections 7.2.1-7.2.3 and 7.2.5 in Lin et al. (2022), *An
Introduction to Python Programming for Scientists and
Engineers.*
```

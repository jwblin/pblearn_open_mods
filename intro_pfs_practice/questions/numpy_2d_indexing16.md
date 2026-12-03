---
id: intro_pfs_practice.numpy_2d_indexing16
type: code
title: Selecting one growth week's canopy cover across all plots
teaches: numpy_2d_indexing
requires: numpy_2d_arrays
---
An agronomist measures canopy cover (percent) for `3` plots across `4`
growth weeks, arranging readings one row per plot and one column per
week: `[[20, 35, 55, 70], [18, 30, 50, 65], [22, 38, 58, 75]]`. Import
`numpy` under its conventional alias `np`. Assign `canopy_cover` the
array built from that nested list, then print the reading from every row
at the fourth column.

```starter
# your code here
```

```expected
[70 65 75]
```

```solution
import numpy as np

canopy_cover = np.array([[20, 35, 55, 70], [18, 30, 50, 65], [22, 38, 58, 75]])
print(canopy_cover[:, 3])
```

```learn_more
For more information on two-dimensional NumPy array indexing,
see Sections 7.2.1-7.2.3 and 7.2.5 in Lin et al. (2022), *An
Introduction to Python Programming for Scientists and
Engineers.*
```

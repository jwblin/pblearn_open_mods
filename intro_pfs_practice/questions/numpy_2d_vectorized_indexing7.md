---
id: intro_pfs_practice.numpy_2d_vectorized_indexing7
type: code
title: Selecting shallow quakes from a seismic catalog grid
teaches: numpy_2d_vectorized_indexing
requires: numpy_2d_indexing, numpy_2d_vectorized_ops
---
A seismologist records the depth (in km) of `9` earthquakes arranged in
a `3`-row, `3`-column catalog grid, grouped by region: `[[12, 45, 8],
[60, 15, 5], [30, 70, 20]]`. Import `numpy` under its conventional alias
`np`. Assign `depth_m` the array built from that nested list, then print
only the entries below `20`.

```starter
# your code here
```

```expected
[12  8 15  5]
```

```solution
import numpy as np

depth_m = np.array([[12, 45, 8], [60, 15, 5], [30, 70, 20]])
print(depth_m[depth_m < 20])
```

```learn_more
For more information on boolean arrays and indexing and
operations using array syntax in two-dimensional NumPy arrays,
see Sections 7.2.4 and 13.2.2-13.2.3 in Lin et al. (2022), *An
Introduction to Python Programming for Scientists and
Engineers.*
```

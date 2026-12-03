---
id: intro_pfs_practice.numpy_2d_arrays15
type: code
title: Creating a baseline sensor mask for seismic stations
teaches: numpy_2d_arrays
requires: numpy_1d_arrays
---
A seismologist needs a baseline sensor mask covering `2` stations and `4` time
windows, with every entry starting at one before any corrections are applied:
`2` rows (one per station), `4` columns (one per time window). Import `numpy`
under its conventional alias `np`. Assign `mask` an array holding that grid of
ones, then print `mask`.

```starter
# your code here
```

```expected
[[1. 1. 1. 1.]
 [1. 1. 1. 1.]]
```

```solution
import numpy as np

mask = np.ones((2, 4))
print(mask)
```

```learn_more
For more information on creating basic two-dimensional NumPy
arrays, see Sections 7.2.1-7.2.2 in Lin et al. (2022), *An
Introduction to Python Programming for Scientists and
Engineers.*
```

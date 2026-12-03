---
id: intro_pfs_practice.numpy_2d_arrays16
type: code
title: Creating a baseline weighting grid for telescope exposures
teaches: numpy_2d_arrays
requires: numpy_1d_arrays
---
An astronomer needs a baseline weighting grid for combining `3` telescope
exposures, each divided into `5` regions, before any region-specific weighting
is applied: `3` rows (one per exposure), `5` columns (one per region), every
entry starting at one. Import `numpy` under its conventional alias `np`. Assign
`weights` an array holding that grid of ones, then print `weights`.

```starter
# your code here
```

```expected
[[1. 1. 1. 1. 1.]
 [1. 1. 1. 1. 1.]
 [1. 1. 1. 1. 1.]]
```

```solution
import numpy as np

weights = np.ones((3, 5))
print(weights)
```

```learn_more
For more information on creating basic two-dimensional NumPy
arrays, see Sections 7.2.1-7.2.2 in Lin et al. (2022), *An
Introduction to Python Programming for Scientists and
Engineers.*
```

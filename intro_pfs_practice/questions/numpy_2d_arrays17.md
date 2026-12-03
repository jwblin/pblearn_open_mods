---
id: intro_pfs_practice.numpy_2d_arrays17
type: code
title: Creating a baseline correction grid for medical scan slices
teaches: numpy_2d_arrays
requires: numpy_1d_arrays
---
A radiologist needs a baseline brightness-correction grid for `2` scan slices,
each divided into `3` regions, before any region-specific correction is
applied: `2` rows (one per slice), `3` columns (one per region), every entry
starting at one. Import `numpy` under its conventional alias `np`. Assign
`correction` an array holding that grid of ones, then print `correction`.

```starter
# your code here
```

```expected
[[1. 1. 1.]
 [1. 1. 1.]]
```

```solution
import numpy as np

correction = np.ones((2, 3))
print(correction)
```

```learn_more
For more information on creating basic two-dimensional NumPy
arrays, see Sections 7.2.1-7.2.2 in Lin et al. (2022), *An
Introduction to Python Programming for Scientists and
Engineers.*
```

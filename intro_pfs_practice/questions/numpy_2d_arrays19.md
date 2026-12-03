---
id: intro_pfs_practice.numpy_2d_arrays19
type: code
title: Creating a baseline dosage-scaling grid for drug trials
teaches: numpy_2d_arrays
requires: numpy_1d_arrays
---
A pharmacologist needs a baseline dosage-scaling grid for `3` drug trials, each
tracked across `3` weeks, before any week-specific scaling is applied: `3` rows
(one per trial), `3` columns (one per week), every entry starting at one.
Import `numpy` under its conventional alias `np`. Assign `scaling` an array
holding that grid of ones, then print `scaling`.

```starter
# your code here
```

```expected
[[1. 1. 1.]
 [1. 1. 1.]
 [1. 1. 1.]]
```

```solution
import numpy as np

scaling = np.ones((3, 3))
print(scaling)
```

```learn_more
For more information on creating basic two-dimensional NumPy
arrays, see Sections 7.2.1-7.2.2 in Lin et al. (2022), *An
Introduction to Python Programming for Scientists and
Engineers.*
```

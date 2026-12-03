---
id: intro_pfs_practice.numpy_2d_arrays18
type: code
title: Creating a baseline efficiency grid for solar panel strings
teaches: numpy_2d_arrays
requires: numpy_1d_arrays
---
A solar-farm engineer needs a baseline efficiency grid for `4` panel strings,
each divided into `2` sections, before any section-specific derating is
applied: `4` rows (one per string), `2` columns (one per section), every entry
starting at one. Import `numpy` under its conventional alias `np`. Assign
`efficiency` an array holding that grid of ones, then print `efficiency`.

```starter
# your code here
```

```expected
[[1. 1.]
 [1. 1.]
 [1. 1.]
 [1. 1.]]
```

```solution
import numpy as np

efficiency = np.ones((4, 2))
print(efficiency)
```

```learn_more
For more information on creating basic two-dimensional NumPy
arrays, see Sections 7.2.1-7.2.2 in Lin et al. (2022), *An
Introduction to Python Programming for Scientists and
Engineers.*
```

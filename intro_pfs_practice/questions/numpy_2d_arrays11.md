---
id: intro_pfs_practice.numpy_2d_arrays11
type: code
title: Creating a placeholder grid for crop-plot irrigation logs
teaches: numpy_2d_arrays
requires: numpy_1d_arrays
---
A farm plans to log irrigation amounts for `2` crop plots across `5` days,
before any watering has happened: `2` rows (one per plot), `5` columns (one per
day), all zero for now. Import `numpy` under its conventional alias `np`.
Assign `irrigation` an array holding that grid of zeros, then print
`irrigation`.

```starter
# your code here
```

```expected
[[0. 0. 0. 0. 0.]
 [0. 0. 0. 0. 0.]]
```

```solution
import numpy as np

irrigation = np.zeros((2, 5))
print(irrigation)
```

```learn_more
For more information on creating basic two-dimensional NumPy
arrays, see Sections 7.2.1-7.2.2 in Lin et al. (2022), *An
Introduction to Python Programming for Scientists and
Engineers.*
```

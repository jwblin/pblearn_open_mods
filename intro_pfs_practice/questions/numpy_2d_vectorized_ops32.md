---
id: intro_pfs_practice.numpy_2d_vectorized_ops32
type: code
title: Applying a per-plot seeding-rate correction across seasons
teaches: numpy_2d_vectorized_ops
requires: numpy_2d_arrays, numpy_1d_vectorized_ops
---
An agronomist records planned seeding rates (in kg/hectare) for `2` seasons
across `3` plots, arranged one row per season and one column per plot:
`[[120.0, 100.0, 110.0], [130.0, 105.0, 115.0]]`. Each plot has its own fixed
correction factor, applied to every season the same way: `[1.1, 0.9, 1.0]`.
Import `numpy` under its conventional alias `np`. Assign `planned` the array
built from the grid, and `correction` the array built from the factor list.
Multiply each plot's own column by its correction factor, in every season, with
no explicit loop. Assign `corrected` the result and print it.

```starter
# your code here
```

```expected
[[132.   90.  110. ]
 [143.   94.5 115. ]]
```

```solution
import numpy as np

planned = np.array([[120.0, 100.0, 110.0], [130.0, 105.0, 115.0]])
correction = np.array([1.1, 0.9, 1.0])
corrected = planned * correction
print(corrected)
```

```learn_more
For more information on boolean arrays and indexing and
operations using array syntax in two-dimensional NumPy arrays,
see Sections 7.2.4 and 13.2.2-13.2.3 in Lin et al. (2022), *An
Introduction to Python Programming for Scientists and
Engineers.*
```

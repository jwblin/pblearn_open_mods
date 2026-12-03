---
id: intro_pfs_practice.numpy_2d_vectorized_ops30
type: code
title: Applying a per-asset depreciation rate to yearly values
teaches: numpy_2d_vectorized_ops
requires: numpy_2d_arrays, numpy_1d_vectorized_ops
---
An accountant records starting value (in $1000s) for `2` equipment classes over
`3` years, arranged one row per class and one column per year: `[[100.0, 100.0,
100.0], [50.0, 50.0, 50.0]]`. Each year has its own fixed depreciation rate,
applied to every class the same way: `[0.9, 0.8, 0.7]`. Import `numpy` under
its conventional alias `np`. Assign `value` the array built from the grid, and
`rate` the array built from the rate list. Multiply each year's own column by
its depreciation rate, for every class, with no explicit loop. Assign
`depreciated` the result and print it.

```starter
# your code here
```

```expected
[[90. 80. 70.]
 [45. 40. 35.]]
```

```solution
import numpy as np

value = np.array([[100.0, 100.0, 100.0], [50.0, 50.0, 50.0]])
rate = np.array([0.9, 0.8, 0.7])
depreciated = value * rate
print(depreciated)
```

```learn_more
For more information on boolean arrays and indexing and
operations using array syntax in two-dimensional NumPy arrays,
see Sections 7.2.4 and 13.2.2-13.2.3 in Lin et al. (2022), *An
Introduction to Python Programming for Scientists and
Engineers.*
```

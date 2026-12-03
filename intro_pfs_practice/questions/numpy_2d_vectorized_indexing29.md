---
id: intro_pfs_practice.numpy_2d_vectorized_indexing29
type: code
title: Printing the boolean array from a torque-grid comparison
teaches: numpy_2d_vectorized_indexing
requires: numpy_2d_indexing, numpy_2d_vectorized_ops
---
A mechanical engineer logs torque readings (in N*m) at `4` points
arranged in a `2`-row, `2`-column calibration grid: `[[12, 28], [35,
19]]`. Import `numpy` under its conventional alias `np`. Assign `torque`
the array built from that nested list. Assign `mask` the result of
`torque > 25` -- don't use it to filter anything yet. Print `mask`
itself, so you can see exactly what a comparison on a whole 2-D array
produces.

```starter
# your code here
```

```expected
[[False  True]
 [ True False]]
```

```solution
import numpy as np

torque = np.array([[12, 28], [35, 19]])
mask = torque > 25
print(mask)
```

```learn_more
For more information on boolean arrays and indexing and
operations using array syntax in two-dimensional NumPy arrays,
see Sections 7.2.4 and 13.2.2-13.2.3 in Lin et al. (2022), *An
Introduction to Python Programming for Scientists and
Engineers.*
```

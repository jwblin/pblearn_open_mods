---
id: intro_pfs_practice.numpy_2d_vectorized_indexing31
type: code
title: Reading one row of a boolean mask of acceleration anomalies
teaches: numpy_2d_vectorized_indexing
requires: numpy_2d_indexing, numpy_2d_vectorized_ops
---
A seismograph logs peak ground acceleration (in g) at `6` points
arranged in a `3`-row, `2`-column grid: `[[0.05, 0.22], [0.09, 0.31],
[0.12, 0.08]]`. Import `numpy` under its conventional alias `np`. Assign
`accel` the array built from that nested list. Assign `mask` the result
of `accel > 0.2`. A boolean array indexes just like any other array:
using numpy's comma notation, print the third row of `mask`, in full.

```starter
# your code here
```

```expected
[False False]
```

```solution
import numpy as np

accel = np.array([[0.05, 0.22], [0.09, 0.31], [0.12, 0.08]])
mask = accel > 0.2
print(mask[2, :])
```

```learn_more
For more information on boolean arrays and indexing and
operations using array syntax in two-dimensional NumPy arrays,
see Sections 7.2.4 and 13.2.2-13.2.3 in Lin et al. (2022), *An
Introduction to Python Programming for Scientists and
Engineers.*
```

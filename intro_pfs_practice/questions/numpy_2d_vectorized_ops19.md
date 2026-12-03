---
id: intro_pfs_practice.numpy_2d_vectorized_ops19
type: code
title: Totaling warehouse shipments by dock across every day
teaches: numpy_2d_vectorized_ops
requires: numpy_2d_arrays, numpy_1d_vectorized_ops
---
A logistics manager records pallets shipped from `3` docks over `3` days,
arranged one row per dock and one column per day: `[[12, 15, 10], [8, 9, 11],
[20, 18, 22]]`. Import `numpy` under its conventional alias `np`. Assign
`pallets` the array built from that nested list. Compute the total pallets
shipped from each dock, added up across every day, with no explicit loop.
Assign `dock_totals` the result and print it.

```starter
# your code here
```

```expected
[37 28 60]
```

```solution
import numpy as np

pallets = np.array([[12, 15, 10], [8, 9, 11], [20, 18, 22]])
dock_totals = pallets.sum(axis=1)
print(dock_totals)
```

```learn_more
For more information on boolean arrays and indexing and
operations using array syntax in two-dimensional NumPy arrays,
see Sections 7.2.4 and 13.2.2-13.2.3 in Lin et al. (2022), *An
Introduction to Python Programming for Scientists and
Engineers.*
```

---
id: intro_pfs_practice.numpy_2d_vectorized_indexing17
type: code
title: Selecting comfortable cabin pressures in a flight-test grid
teaches: numpy_2d_vectorized_indexing
requires: numpy_2d_indexing, numpy_2d_vectorized_ops
---
An aerospace engineer records cabin pressure (in kPa) at `9` points
arranged in a `3`-row, `3`-column flight-test grid: `[[75, 81, 70], [85,
78, 90], [73, 88, 76]]`. Import `numpy` under its conventional alias
`np`. Assign `cabin_pressure` the array built from that nested list,
then print only the entries that fall within the range of `76` to `84`,
inclusive of both ends.

```starter
# your code here
```

```expected
[81 78 76]
```

```solution
import numpy as np

cabin_pressure = np.array([[75, 81, 70], [85, 78, 90], [73, 88, 76]])
print(cabin_pressure[(cabin_pressure >= 76) & (cabin_pressure <= 84)])
```

```learn_more
For more information on boolean arrays and indexing and
operations using array syntax in two-dimensional NumPy arrays,
see Sections 7.2.4 and 13.2.2-13.2.3 in Lin et al. (2022), *An
Introduction to Python Programming for Scientists and
Engineers.*
```

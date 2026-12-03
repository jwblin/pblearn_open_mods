---
id: intro_pfs_practice.numpy_2d_vectorized_ops23
type: code
title: Totaling daily rainfall across every weather station
teaches: numpy_2d_vectorized_ops
requires: numpy_2d_arrays, numpy_1d_vectorized_ops
---
A meteorologist records rainfall (in mm) at `3` stations over `3` days,
arranged one row per station and one column per day: `[[5, 0, 2], [3, 1, 4],
[0, 2, 1]]`. Import `numpy` under its conventional alias `np`. Assign
`rainfall` the array built from that nested list. Compute the total rainfall on
each day, added up across every station, with no explicit loop. Assign
`day_totals` the result and print it.

```starter
# your code here
```

```expected
[8 3 7]
```

```solution
import numpy as np

rainfall = np.array([[5, 0, 2], [3, 1, 4], [0, 2, 1]])
day_totals = rainfall.sum(axis=0)
print(day_totals)
```

```learn_more
For more information on boolean arrays and indexing and
operations using array syntax in two-dimensional NumPy arrays,
see Sections 7.2.4 and 13.2.2-13.2.3 in Lin et al. (2022), *An
Introduction to Python Programming for Scientists and
Engineers.*
```

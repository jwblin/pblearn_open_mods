---
id: intro_pfs_practice.numpy_2d_vectorized_ops21
type: code
title: Totaling seismic station detections across a monitoring week
teaches: numpy_2d_vectorized_ops
requires: numpy_2d_arrays, numpy_1d_vectorized_ops
---
A seismologist records the number of micro-tremors detected by `3` stations
over `3` days, arranged one row per station and one column per day: `[[2, 5,
3], [0, 1, 2], [4, 6, 5]]`. Import `numpy` under its conventional alias `np`.
Assign `tremors` the array built from that nested list. Compute the total
tremors detected at each station, added up across every day, with no explicit
loop. Assign `station_totals` the result and print it.

```starter
# your code here
```

```expected
[10  3 15]
```

```solution
import numpy as np

tremors = np.array([[2, 5, 3], [0, 1, 2], [4, 6, 5]])
station_totals = tremors.sum(axis=1)
print(station_totals)
```

```learn_more
For more information on boolean arrays and indexing and
operations using array syntax in two-dimensional NumPy arrays,
see Sections 7.2.4 and 13.2.2-13.2.3 in Lin et al. (2022), *An
Introduction to Python Programming for Scientists and
Engineers.*
```

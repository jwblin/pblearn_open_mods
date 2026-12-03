---
id: intro_pfs_practice.numpy_2d_indexing15
type: code
title: Selecting one day's tremor readings across all stations
teaches: numpy_2d_indexing
requires: numpy_2d_arrays
---
A seismologist records tremor amplitude (in mm/s) from `3` stations
across `4` days of volcanic unrest, arranging readings one row per
station and one column per day: `[[0.5, 0.8, 1.2, 0.9], [0.3, 0.6, 0.9,
0.7], [0.7, 1.0, 1.4, 1.1]]`. Import `numpy` under its conventional
alias `np`. Assign `tremor` the array built from that nested list, then
print the reading from every row at the second column.

```starter
# your code here
```

```expected
[0.8 0.6 1. ]
```

```solution
import numpy as np

tremor = np.array([[0.5, 0.8, 1.2, 0.9], [0.3, 0.6, 0.9, 0.7], [0.7, 1.0, 1.4, 1.1]])
print(tremor[:, 1])
```

```learn_more
For more information on two-dimensional NumPy array indexing,
see Sections 7.2.1-7.2.3 and 7.2.5 in Lin et al. (2022), *An
Introduction to Python Programming for Scientists and
Engineers.*
```

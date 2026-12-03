---
id: intro_pfs_practice.numpy_2d_indexing13
type: code
title: Selecting one load cycle's readings across all strain gauges
teaches: numpy_2d_indexing
requires: numpy_2d_arrays
---
A structural engineer monitors strain (in microstrain) from `3` gauges
on a beam across `4` load cycles, arranging readings one row per gauge
and one column per cycle: `[[12, 15, 18, 20], [9, 11, 14, 16], [20, 22,
25, 28]]`. Import `numpy` under its conventional alias `np`. Assign
`strain_gauge` the array built from that nested list, then print the
reading from every row at the third column.

```starter
# your code here
```

```expected
[18 14 25]
```

```solution
import numpy as np

strain_gauge = np.array([[12, 15, 18, 20], [9, 11, 14, 16], [20, 22, 25, 28]])
print(strain_gauge[:, 2])
```

```learn_more
For more information on two-dimensional NumPy array indexing,
see Sections 7.2.1-7.2.3 and 7.2.5 in Lin et al. (2022), *An
Introduction to Python Programming for Scientists and
Engineers.*
```

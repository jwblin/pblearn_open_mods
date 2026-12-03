---
id: intro_pfs_practice.numpy_2d_indexing11
type: code
title: Selecting one monitoring point's full settlement profile
teaches: numpy_2d_indexing
requires: numpy_2d_arrays
---
A geotechnical engineer measures foundation settlement (in mm) at `3`
monitoring points across `3` construction phases, arranging readings one
row per point and one column per phase: `[[2.1, 4.5, 6.8], [1.8, 3.9,
5.5], [2.5, 5.0, 7.2]]`. Import `numpy` under its conventional alias
`np`. Assign `settlement` the array built from that nested list, then
print the full set of readings, across every column, for the second row.

```starter
# your code here
```

```expected
[1.8 3.9 5.5]
```

```solution
import numpy as np

settlement = np.array([[2.1, 4.5, 6.8], [1.8, 3.9, 5.5], [2.5, 5.0, 7.2]])
print(settlement[1])
```

```learn_more
For more information on two-dimensional NumPy array indexing,
see Sections 7.2.1-7.2.3 and 7.2.5 in Lin et al. (2022), *An
Introduction to Python Programming for Scientists and
Engineers.*
```

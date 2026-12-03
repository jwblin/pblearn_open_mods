---
id: intro_pfs_practice.numpy_2d_indexing12
type: code
title: Selecting one dive day's readings across all reef stations
teaches: numpy_2d_indexing
requires: numpy_2d_arrays
---
A marine biologist records dissolved oxygen saturation (percent) at `3`
reef stations across `5` dive days, arranging readings one row per
station and one column per day: `[[88, 85, 90, 87, 86], [92, 90, 93, 91,
89], [80, 78, 82, 79, 81]]`. Import `numpy` under its conventional alias
`np`. Assign `o2_sat` the array built from that nested list, then print
the reading from every row at the fourth column.

```starter
# your code here
```

```expected
[87 91 79]
```

```solution
import numpy as np

o2_sat = np.array([[88, 85, 90, 87, 86], [92, 90, 93, 91, 89], [80, 78, 82, 79, 81]])
print(o2_sat[:, 3])
```

```learn_more
For more information on two-dimensional NumPy array indexing,
see Sections 7.2.1-7.2.3 and 7.2.5 in Lin et al. (2022), *An
Introduction to Python Programming for Scientists and
Engineers.*
```

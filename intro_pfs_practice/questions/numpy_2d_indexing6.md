---
id: intro_pfs_practice.numpy_2d_indexing6
type: code
title: Accessing a single spindle-speed reading
teaches: numpy_2d_indexing
requires: numpy_2d_arrays
---
A machinist logs lathe spindle speed (in RPM) across `3` runs and `3`
gear settings, arranging readings one row per run and one column per
gear setting: `[[800, 1200, 1600], [820, 1210, 1590], [795, 1190,
1610]]`. Import `numpy` under its conventional alias `np`. Assign
`spindle_rpm` the array built from that nested list, then print the
reading from the second row's third column.

```starter
# your code here
```

```expected
1590
```

```solution
import numpy as np

spindle_rpm = np.array([[800, 1200, 1600], [820, 1210, 1590], [795, 1190, 1610]])
print(spindle_rpm[1, 2])
```

```learn_more
For more information on two-dimensional NumPy array indexing,
see Sections 7.2.1-7.2.3 and 7.2.5 in Lin et al. (2022), *An
Introduction to Python Programming for Scientists and
Engineers.*
```

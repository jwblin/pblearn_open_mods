---
id: intro_pfs_practice.numpy_2d_indexing8
type: code
title: Selecting one station's full humidity profile
teaches: numpy_2d_indexing
requires: numpy_2d_arrays
---
A meteorologist records relative humidity (percent) at `3` weather
stations across `4` hours, arranging readings one row per station and
one column per hour: `[[55, 58, 60, 57], [70, 72, 68, 71], [40, 42, 45,
41]]`. Import `numpy` under its conventional alias `np`. Assign
`humidity_profile` the array built from that nested list, then print the
full set of readings, across every column, for the third row.

```starter
# your code here
```

```expected
[40 42 45 41]
```

```solution
import numpy as np

humidity_profile = np.array([[55, 58, 60, 57], [70, 72, 68, 71], [40, 42, 45, 41]])
print(humidity_profile[2])
```

```learn_more
For more information on two-dimensional NumPy array indexing,
see Sections 7.2.1-7.2.3 and 7.2.5 in Lin et al. (2022), *An
Introduction to Python Programming for Scientists and
Engineers.*
```

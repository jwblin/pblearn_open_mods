---
id: intro_pfs_practice.numpy_2d_arrays6
type: code
title: Recording a grid of turbine vibration readings
teaches: numpy_2d_arrays
requires: numpy_1d_arrays
---
A wind-turbine technician records vibration levels (in mm/s) from `4` turbines
across `2` sensors each, arranged one row per turbine and one column per
sensor: `[[2.1, 1.8], [2.4, 2.0], [1.9, 1.7], [2.6, 2.2]]`. Import `numpy`
under its conventional alias `np`. Assign `vibration` the array built from that
nested list, then print `vibration`.

```starter
# your code here
```

```expected
[[2.1 1.8]
 [2.4 2. ]
 [1.9 1.7]
 [2.6 2.2]]
```

```solution
import numpy as np

vibration = np.array([[2.1, 1.8], [2.4, 2.0], [1.9, 1.7], [2.6, 2.2]])
print(vibration)
```

```learn_more
For more information on creating basic two-dimensional NumPy
arrays, see Sections 7.2.1-7.2.2 in Lin et al. (2022), *An
Introduction to Python Programming for Scientists and
Engineers.*
```

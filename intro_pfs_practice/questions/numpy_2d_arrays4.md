---
id: intro_pfs_practice.numpy_2d_arrays4
type: code
title: Recording a grid of reactor pressure readings
teaches: numpy_2d_arrays
requires: numpy_1d_arrays
---
A nuclear engineer records pressure (in MPa) from `3` reactors across `2`
shifts, arranged one row per reactor and one column per shift: `[[15.2, 15.0],
[14.8, 14.9], [15.5, 15.1]]`. Import `numpy` under its conventional alias `np`.
Assign `pressure` the array built from that nested list, then print `pressure`.

```starter
# your code here
```

```expected
[[15.2 15. ]
 [14.8 14.9]
 [15.5 15.1]]
```

```solution
import numpy as np

pressure = np.array([[15.2, 15.0], [14.8, 14.9], [15.5, 15.1]])
print(pressure)
```

```learn_more
For more information on creating basic two-dimensional NumPy
arrays, see Sections 7.2.1-7.2.2 in Lin et al. (2022), *An
Introduction to Python Programming for Scientists and
Engineers.*
```

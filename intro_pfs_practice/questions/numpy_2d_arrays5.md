---
id: intro_pfs_practice.numpy_2d_arrays5
type: code
title: Recording a grid of glacier ice-thickness measurements
teaches: numpy_2d_arrays
requires: numpy_1d_arrays
---
A glaciologist records ice thickness (in meters) at `2` survey lines, each
measured at `3` points, arranged one row per line and one column per point:
`[[220, 215, 230], [180, 175, 190]]`. Import `numpy` under its conventional
alias `np`. Assign `thickness` the array built from that nested list, then
print `thickness`.

```starter
# your code here
```

```expected
[[220 215 230]
 [180 175 190]]
```

```solution
import numpy as np

thickness = np.array([[220, 215, 230], [180, 175, 190]])
print(thickness)
```

```learn_more
For more information on creating basic two-dimensional NumPy
arrays, see Sections 7.2.1-7.2.2 in Lin et al. (2022), *An
Introduction to Python Programming for Scientists and
Engineers.*
```

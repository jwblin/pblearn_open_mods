---
id: intro_pfs_practice.numpy_2d_arrays8
type: code
title: Recording a grid of forest canopy heights
teaches: numpy_2d_arrays
requires: numpy_1d_arrays
---
A forester records canopy height (in meters) at `3` plots, each measured by `2`
methods, arranged one row per plot and one column per method: `[[18.2, 17.9],
[22.5, 22.1], [15.0, 14.8]]`. Import `numpy` under its conventional alias `np`.
Assign `canopy` the array built from that nested list, then print `canopy`.

```starter
# your code here
```

```expected
[[18.2 17.9]
 [22.5 22.1]
 [15.  14.8]]
```

```solution
import numpy as np

canopy = np.array([[18.2, 17.9], [22.5, 22.1], [15.0, 14.8]])
print(canopy)
```

```learn_more
For more information on creating basic two-dimensional NumPy
arrays, see Sections 7.2.1-7.2.2 in Lin et al. (2022), *An
Introduction to Python Programming for Scientists and
Engineers.*
```

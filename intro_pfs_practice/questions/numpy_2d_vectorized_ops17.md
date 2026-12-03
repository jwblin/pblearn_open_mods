---
id: intro_pfs_practice.numpy_2d_vectorized_ops17
type: code
title: Converting a grid of core-sample depths to meters
teaches: numpy_2d_vectorized_ops
requires: numpy_2d_arrays, numpy_1d_vectorized_ops
---
A geologist records core-sample depths (in cm) at `2` boreholes across `3`
segments, arranged one row per borehole and one column per segment: `[[250,
500, 750], [100, 350, 600]]`. Import `numpy` under its conventional alias `np`.
Assign `depths_cm` the array built from that nested list. Convert every depth
in the grid to meters,

$$\text{depth\_m} = \frac{\text{depth\_cm}}{100}$$

applied to the whole grid at once, with no explicit loop. Assign `depths_m` the
result and print it.

```starter
# your code here
```

```expected
[[2.5 5.  7.5]
 [1.  3.5 6. ]]
```

```solution
import numpy as np

depths_cm = np.array([[250, 500, 750], [100, 350, 600]])
depths_m = depths_cm / 100
print(depths_m)
```

```learn_more
For more information on boolean arrays and indexing and
operations using array syntax in two-dimensional NumPy arrays,
see Sections 7.2.4 and 13.2.2-13.2.3 in Lin et al. (2022), *An
Introduction to Python Programming for Scientists and
Engineers.*
```

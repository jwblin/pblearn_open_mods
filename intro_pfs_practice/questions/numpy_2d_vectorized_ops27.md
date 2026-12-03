---
id: intro_pfs_practice.numpy_2d_vectorized_ops27
type: code
title: Applying a per-sensor calibration offset to every trial
teaches: numpy_2d_vectorized_ops
requires: numpy_2d_arrays, numpy_1d_vectorized_ops
---
A lab runs `3` trials on the same `3` sensors, arranging the raw readings in a
grid with one row per trial and one column per sensor: `[[10, 20, 30], [12, 22,
32], [11, 19, 29]]`. Each sensor has its own fixed calibration offset, applied
to every trial the same way: `[2, -1, 0]`. Import `numpy` under its
conventional alias `np`. Assign `readings` the array built from the grid, and
`offsets` the array built from the offset list. Add each sensor's offset to its
own column, in every row, with no explicit loop. Assign `corrected` the result
and print it.

```starter
# your code here
```

```expected
[[12 19 30]
 [14 21 32]
 [13 18 29]]
```

```solution
import numpy as np

readings = np.array([[10, 20, 30], [12, 22, 32], [11, 19, 29]])
offsets = np.array([2, -1, 0])
corrected = readings + offsets
print(corrected)
```

```learn_more
For more information on boolean arrays and indexing and
operations using array syntax in two-dimensional NumPy arrays,
see Sections 7.2.4 and 13.2.2-13.2.3 in Lin et al. (2022), *An
Introduction to Python Programming for Scientists and
Engineers.*
```

---
id: intro_pfs_practice.numpy_2d_arrays20
type: code
title: Checking the shape of a temperature grid
teaches: numpy_2d_arrays
requires: numpy_1d_arrays
---
An oceanographer records water temperature (in Celsius) at `2` depths and `4`
times of day, arranged one row per depth and one column per time: `[[15.2,
15.0, 14.8, 14.9], [8.1, 8.0, 7.9, 8.2]]`. Import `numpy` under its
conventional alias `np`. Assign `temperatures` the array built from that nested
list, then print its shape.

```starter
# your code here
```

```expected
(2, 4)
```

```solution
import numpy as np

temperatures = np.array([[15.2, 15.0, 14.8, 14.9], [8.1, 8.0, 7.9, 8.2]])
print(temperatures.shape)
```

```learn_more
For more information on creating basic two-dimensional NumPy
arrays, see Sections 7.2.1-7.2.2 in Lin et al. (2022), *An
Introduction to Python Programming for Scientists and
Engineers.*
```

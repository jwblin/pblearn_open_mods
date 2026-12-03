---
id: intro_pfs_practice.numpy_2d_arrays22
type: code
title: Checking the shape of a fermentation-batch grid
teaches: numpy_2d_arrays
requires: numpy_1d_arrays
---
A food scientist records sugar content from `2` fermentation batches sampled at
`5` time points, arranged one row per batch and one column per time point:
`[[22.0, 18.5, 14.0, 9.5, 5.0], [20.0, 16.0, 12.0, 8.0, 4.0]]`. Import `numpy`
under its conventional alias `np`. Assign `sugar` the array built from that
nested list, then print its shape.

```starter
# your code here
```

```expected
(2, 5)
```

```solution
import numpy as np

sugar = np.array([[22.0, 18.5, 14.0, 9.5, 5.0], [20.0, 16.0, 12.0, 8.0, 4.0]])
print(sugar.shape)
```

```learn_more
For more information on creating basic two-dimensional NumPy
arrays, see Sections 7.2.1-7.2.2 in Lin et al. (2022), *An
Introduction to Python Programming for Scientists and
Engineers.*
```

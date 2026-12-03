---
id: intro_pfs_practice.numpy_2d_arrays23
type: code
title: Checking the shape of a textile tensile-test grid
teaches: numpy_2d_arrays
requires: numpy_1d_arrays
---
A textile engineer records tensile strength (in N) from `4` fabric samples
tested at `2` humidity levels, arranged one row per sample and one column per
humidity level: `[[85, 80], [90, 86], [78, 74], [95, 91]]`. Import `numpy`
under its conventional alias `np`. Assign `tensile` the array built from that
nested list, then print its shape.

```starter
# your code here
```

```expected
(4, 2)
```

```solution
import numpy as np

tensile = np.array([[85, 80], [90, 86], [78, 74], [95, 91]])
print(tensile.shape)
```

```learn_more
For more information on creating basic two-dimensional NumPy
arrays, see Sections 7.2.1-7.2.2 in Lin et al. (2022), *An
Introduction to Python Programming for Scientists and
Engineers.*
```

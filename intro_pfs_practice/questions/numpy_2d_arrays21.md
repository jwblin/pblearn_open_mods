---
id: intro_pfs_practice.numpy_2d_arrays21
type: code
title: Checking the shape of a volcano gas-emission grid
teaches: numpy_2d_arrays
requires: numpy_1d_arrays
---
A volcanologist records sulfur-dioxide emission rates at `3` vents across `2`
survey days, arranged one row per vent and one column per day: `[[120, 135],
[80, 95], [200, 210]]`. Import `numpy` under its conventional alias `np`.
Assign `emissions` the array built from that nested list, then print its shape.

```starter
# your code here
```

```expected
(3, 2)
```

```solution
import numpy as np

emissions = np.array([[120, 135], [80, 95], [200, 210]])
print(emissions.shape)
```

```learn_more
For more information on creating basic two-dimensional NumPy
arrays, see Sections 7.2.1-7.2.2 in Lin et al. (2022), *An
Introduction to Python Programming for Scientists and
Engineers.*
```

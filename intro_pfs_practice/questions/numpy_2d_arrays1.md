---
id: intro_pfs_practice.numpy_2d_arrays1
type: code
title: Recording a grid of pixel brightness values
teaches: numpy_2d_arrays
requires: numpy_1d_arrays
---
A telescope records pixel brightness values from a `2`-row, `3`-column patch of
a star field: `[[120, 135, 98], [110, 142, 105]]`. Import `numpy` under its
conventional alias `np`. Assign `brightness` the array built from that nested
list, then print `brightness`.

```starter
# your code here
```

```expected
[[120 135  98]
 [110 142 105]]
```

```solution
import numpy as np

brightness = np.array([[120, 135, 98], [110, 142, 105]])
print(brightness)
```

```learn_more
For more information on creating basic two-dimensional NumPy
arrays, see Sections 7.2.1-7.2.2 in Lin et al. (2022), *An
Introduction to Python Programming for Scientists and
Engineers.*
```

---
id: intro_pfs_practice.numpy_2d_arrays33
type: code
title: Recording wind-tunnel drag readings from a tuple of tuples
teaches: numpy_2d_arrays
requires: numpy_1d_arrays
---
An aerospace engineer records drag coefficients for `3` model shapes, each
tested at `2` wind speeds, recorded as the tuple of tuples `((0.32, 0.30),
(0.45, 0.42), (0.28, 0.26))`. Import `numpy` under its conventional alias `np`.
Assign `drag` the array built from that data, then print `drag`.

```starter
# your code here
```

```expected
[[0.32 0.3 ]
 [0.45 0.42]
 [0.28 0.26]]
```

```solution
import numpy as np

drag = np.array(((0.32, 0.30), (0.45, 0.42), (0.28, 0.26)))
print(drag)
```

```learn_more
For more information on creating basic two-dimensional NumPy
arrays, see Sections 7.2.1-7.2.2 in Lin et al. (2022), *An
Introduction to Python Programming for Scientists and
Engineers.*
```

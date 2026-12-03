---
id: intro_pfs_practice.numpy_2d_arrays32
type: code
title: Recording calibration offsets from a tuple of tuples
teaches: numpy_2d_arrays
requires: numpy_1d_arrays
---
An instrument technician records calibration offsets for `2` gauges, each
checked against `2` reference standards, recorded as the tuple of tuples
`((0.1, -0.2), (0.0, 0.3))`. Import `numpy` under its conventional alias `np`.
Assign `offsets` the array built from that data, then print `offsets`.

```starter
# your code here
```

```expected
[[ 0.1 -0.2]
 [ 0.   0.3]]
```

```solution
import numpy as np

offsets = np.array(((0.1, -0.2), (0.0, 0.3)))
print(offsets)
```

```learn_more
For more information on creating basic two-dimensional NumPy
arrays, see Sections 7.2.1-7.2.2 in Lin et al. (2022), *An
Introduction to Python Programming for Scientists and
Engineers.*
```

---
id: intro_pfs_practice.numpy_2d_arrays24
type: code
title: Checking the shape of a veterinary dosing grid
teaches: numpy_2d_arrays
requires: numpy_1d_arrays
---
A veterinarian records a medication dose (in mg) given to `3` animals across
`3` follow-up visits, arranged one row per animal and one column per visit:
`[[50, 45, 40], [30, 28, 25], [70, 65, 60]]`. Import `numpy` under its
conventional alias `np`. Assign `doses` the array built from that nested list,
then print its shape.

```starter
# your code here
```

```expected
(3, 3)
```

```solution
import numpy as np

doses = np.array([[50, 45, 40], [30, 28, 25], [70, 65, 60]])
print(doses.shape)
```

```learn_more
For more information on creating basic two-dimensional NumPy
arrays, see Sections 7.2.1-7.2.2 in Lin et al. (2022), *An
Introduction to Python Programming for Scientists and
Engineers.*
```

---
id: intro_pfs_practice.numpy_2d_arrays10
type: code
title: Creating a placeholder grid for patient vitals
teaches: numpy_2d_arrays
requires: numpy_1d_arrays
---
A hospital ward plans to log one vital-sign reading for each of `4` patients at
each of `2` checkpoints, before any data comes in: `4` rows (one per patient),
`2` columns (one per checkpoint), all zero for now. Import `numpy` under its
conventional alias `np`. Assign `vitals` an array holding that grid of zeros,
then print `vitals`.

```starter
# your code here
```

```expected
[[0. 0.]
 [0. 0.]
 [0. 0.]
 [0. 0.]]
```

```solution
import numpy as np

vitals = np.zeros((4, 2))
print(vitals)
```

```learn_more
For more information on creating basic two-dimensional NumPy
arrays, see Sections 7.2.1-7.2.2 in Lin et al. (2022), *An
Introduction to Python Programming for Scientists and
Engineers.*
```

---
id: intro_pfs_practice.numpy_2d_arrays50
type: mc
title: Comparing a 1-D array's shape to a single-row 2-D array's
teaches: numpy_2d_arrays
requires: numpy_1d_arrays
choices:
  - True
  - False
  - Error
  - (3,)
answer: b
---

Without running any code, what does the following program print?

```
import numpy as np

a = np.array([1, 2, 3])
b = np.array([[1, 2, 3]])
print(a.shape == b.shape)
```

```learn_more
For more information on creating basic two-dimensional NumPy
arrays, see Sections 7.2.1-7.2.2 in Lin et al. (2022), *An
Introduction to Python Programming for Scientists and
Engineers.*
```

---
id: intro_pfs_practice.numpy_1d_vectorized_ops50
type: mc
title: Predicting the output of subtracting a scalar from an array
teaches: numpy_1d_vectorized_ops
requires: numpy_1d_arrays, arithmetic
choices:
  - [500 1000 1500]
  - [-95 -90 -85]
  - [-95 -90 -85]
  - Error
answer: c
---

Without running any code, what does the following program print?

```
import numpy as np

data = np.array([5, 10, 15])
print(data - 100)
```

```learn_more
For more information on basic NumPy arrays, see Sections 5.2.6,
6.2.1-6.2.3, and 9.2.2 in Lin et al. (2022), *An Introduction to
Python Programming for Scientists and Engineers.*
```

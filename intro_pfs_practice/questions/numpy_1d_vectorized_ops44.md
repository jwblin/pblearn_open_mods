---
id: intro_pfs_practice.numpy_1d_vectorized_ops44
type: mc
title: Predicting the output of floor-dividing an array by a scalar
teaches: numpy_1d_vectorized_ops
requires: numpy_1d_arrays, arithmetic
choices:
  - [3 5 8]
  - [3.4 5.8 8.8]
  - [2 4 4]
  - Error
answer: a
---

Without running any code, what does the following program print?

```
import numpy as np

data = np.array([17, 29, 44])
print(data // 5)
```

```learn_more
For more information on basic NumPy arrays, see Sections 5.2.6,
6.2.1-6.2.3, and 9.2.2 in Lin et al. (2022), *An Introduction to
Python Programming for Scientists and Engineers.*
```

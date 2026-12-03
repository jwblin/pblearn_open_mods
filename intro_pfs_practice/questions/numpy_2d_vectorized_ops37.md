---
id: intro_pfs_practice.numpy_2d_vectorized_ops37
type: short
title: Predicting the shape of a grid broadcast with a 1-D array
teaches: numpy_2d_vectorized_ops
requires: numpy_2d_arrays, numpy_1d_vectorized_ops
answer:
  - (2, 2)
  - (2,2)
---

Without running any code, what is the shape of `result` after the following
program runs?

```
import numpy as np

grid = np.array([[1, 2], [3, 4]])
row = np.array([10, 20])
result = grid + row
```

```learn_more
For more information on boolean arrays and indexing and
operations using array syntax in two-dimensional NumPy arrays,
see Sections 7.2.4 and 13.2.2-13.2.3 in Lin et al. (2022), *An
Introduction to Python Programming for Scientists and
Engineers.*
```

---
id: intro_pfs_practice.numpy_2d_vectorized_ops38
type: mc
title: Predicting the output of broadcasting a 1-D array across a grid
teaches: numpy_2d_vectorized_ops
requires: numpy_2d_arrays, numpy_1d_vectorized_ops
choices:
  - [[11 22] [13 24]]
  - [[11 21] [13 23]]
  - [[1 2 10 20] [3 4 10 20]]
  - Error
answer: a
---

Without running any code, what does the following program print?

```
import numpy as np

a = np.array([[1, 2], [3, 4]])
b = np.array([10, 20])
print(a + b)
```

```learn_more
For more information on boolean arrays and indexing and
operations using array syntax in two-dimensional NumPy arrays,
see Sections 7.2.4 and 13.2.2-13.2.3 in Lin et al. (2022), *An
Introduction to Python Programming for Scientists and
Engineers.*
```

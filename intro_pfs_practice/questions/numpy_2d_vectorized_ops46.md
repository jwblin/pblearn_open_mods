---
id: intro_pfs_practice.numpy_2d_vectorized_ops46
type: mc
title: Predicting the output of broadcasting a row across every row
teaches: numpy_2d_vectorized_ops
requires: numpy_2d_arrays, numpy_1d_vectorized_ops
choices:
  - [[11 22 33] [14 25 36]]
  - [[11 22 33] [14 25 36]]
  - Error
  - [[10 20 30] [10 20 30]]
answer: a
---

Without running any code, what does the following program print?

```
import numpy as np

grid = np.array([[1, 2, 3], [4, 5, 6]])
row = np.array([10, 20, 30])
print(grid + row)
```

```learn_more
For more information on boolean arrays and indexing and
operations using array syntax in two-dimensional NumPy arrays,
see Sections 7.2.4 and 13.2.2-13.2.3 in Lin et al. (2022), *An
Introduction to Python Programming for Scientists and
Engineers.*
```

---
id: intro_pfs_practice.numpy_2d_vectorized_ops50
type: mc
title: Predicting the output of floor-dividing a grid by a scalar
teaches: numpy_2d_vectorized_ops
requires: numpy_2d_arrays, numpy_1d_vectorized_ops
choices:
  - [[1 1] [2 3]]
  - [[1.2 1.8] [2.5 3.1]]
  - [[2 8] [5 1]]
  - Error
answer: a
---

Without running any code, what does the following program print?

```
import numpy as np

grid = np.array([[12, 18], [25, 31]])
print(grid // 10)
```

```learn_more
For more information on boolean arrays and indexing and
operations using array syntax in two-dimensional NumPy arrays,
see Sections 7.2.4 and 13.2.2-13.2.3 in Lin et al. (2022), *An
Introduction to Python Programming for Scientists and
Engineers.*
```

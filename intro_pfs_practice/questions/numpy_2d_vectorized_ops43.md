---
id: intro_pfs_practice.numpy_2d_vectorized_ops43
type: mc
title: Predicting the output of scaling a grid by a scalar
teaches: numpy_2d_vectorized_ops
requires: numpy_2d_arrays, numpy_1d_vectorized_ops
choices:
  - [[4 8] [12 16] [20 24]]
  - [[ 4  8] [12 16] [20 24]]
  - [[1 2] [3 4] [5 6]]
  - Error
answer: b
---

Without running any code, what does the following program print?

```
import numpy as np

grid = np.array([[2, 4], [6, 8], [10, 12]])
print(grid * 2)
```

```learn_more
For more information on boolean arrays and indexing and
operations using array syntax in two-dimensional NumPy arrays,
see Sections 7.2.4 and 13.2.2-13.2.3 in Lin et al. (2022), *An
Introduction to Python Programming for Scientists and
Engineers.*
```

---
id: intro_pfs_practice.numpy_2d_vectorized_indexing35
type: mc
title: Predicting the dimensionality printed from a masked grid
teaches: numpy_2d_vectorized_indexing
requires: numpy_2d_indexing, numpy_2d_vectorized_ops
choices:
  - 2
  - 1
  - 0
  - Error
answer: b
---
Without running any code, what does the following program print?

```
import numpy as np

grid = np.array([[2, 9], [7, 4]])
result = grid[grid > 5]
print(result.ndim)
```

```learn_more
For more information on boolean arrays and indexing and
operations using array syntax in two-dimensional NumPy arrays,
see Sections 7.2.4 and 13.2.2-13.2.3 in Lin et al. (2022), *An
Introduction to Python Programming for Scientists and
Engineers.*
```

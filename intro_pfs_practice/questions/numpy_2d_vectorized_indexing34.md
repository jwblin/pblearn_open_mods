---
id: intro_pfs_practice.numpy_2d_vectorized_indexing34
type: mc
title: Predicting the output of boolean masking a sensor grid
teaches: numpy_2d_vectorized_indexing
requires: numpy_2d_indexing, numpy_2d_vectorized_ops
choices:
  - [12 18]
  - [[12] [18]]
  - [5 3]
  - Error
answer: a
---
Without running any code, what does the following program print?

```
import numpy as np

grid = np.array([[5, 12], [18, 3]])
print(grid[grid > 10])
```

```learn_more
For more information on boolean arrays and indexing and
operations using array syntax in two-dimensional NumPy arrays,
see Sections 7.2.4 and 13.2.2-13.2.3 in Lin et al. (2022), *An
Introduction to Python Programming for Scientists and
Engineers.*
```

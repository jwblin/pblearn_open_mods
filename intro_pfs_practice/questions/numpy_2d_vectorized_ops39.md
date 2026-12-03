---
id: intro_pfs_practice.numpy_2d_vectorized_ops39
type: mc
title: Predicting the output of subtracting two grids
teaches: numpy_2d_vectorized_ops
requires: numpy_2d_arrays, numpy_1d_vectorized_ops
choices:
  - Error
  - [[ 9 18] [27 36]]
  - [[11 22] [33 44]]
  - [[10 18] [27 36]]
answer: b
---

Without running any code, what does the following program print?

```
import numpy as np

a = np.array([[10, 20], [30, 40]])
b = np.array([[1, 2], [3, 4]])
print(a - b)
```

```learn_more
For more information on boolean arrays and indexing and
operations using array syntax in two-dimensional NumPy arrays,
see Sections 7.2.4 and 13.2.2-13.2.3 in Lin et al. (2022), *An
Introduction to Python Programming for Scientists and
Engineers.*
```

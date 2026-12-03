---
id: intro_pfs_practice.numpy_2d_vectorized_ops40
type: mc
title: Predicting the output of summing each row of a grid
teaches: numpy_2d_vectorized_ops
requires: numpy_2d_arrays, numpy_1d_vectorized_ops
choices:
  - [5 7 9]
  - 21
  - [ 6 15]
  - Error
answer: c
---

Without running any code, what does the following program print?

```
import numpy as np

m = np.array([[1, 2, 3], [4, 5, 6]])
print(m.sum(axis=1))
```

```learn_more
For more information on boolean arrays and indexing and
operations using array syntax in two-dimensional NumPy arrays,
see Sections 7.2.4 and 13.2.2-13.2.3 in Lin et al. (2022), *An
Introduction to Python Programming for Scientists and
Engineers.*
```

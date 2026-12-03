---
id: intro_pfs_practice.numpy_2d_vectorized_indexing45
type: mc
title: Predicting the output of a basic boolean mask on a flux grid
teaches: numpy_2d_vectorized_indexing
requires: numpy_2d_indexing, numpy_2d_vectorized_ops
choices:
  - [5 2]
  - [[18] [23]]
  - Error
  - [18 23]
answer: d
---
Without running any code, what does the following program print?

```
import numpy as np

flux = np.array([[5, 18], [2, 23]])
print(flux[flux > 10])
```

```learn_more
For more information on boolean arrays and indexing and
operations using array syntax in two-dimensional NumPy arrays,
see Sections 7.2.4 and 13.2.2-13.2.3 in Lin et al. (2022), *An
Introduction to Python Programming for Scientists and
Engineers.*
```

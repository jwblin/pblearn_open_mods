---
id: intro_pfs_practice.numpy_2d_vectorized_ops49
type: mc
title: Predicting the output of a grid expression with two operators
teaches: numpy_2d_vectorized_ops
requires: numpy_2d_arrays, numpy_1d_vectorized_ops
choices:
  - [[0 2] [4 6]]
  - [[2 6] [10 14]]
  - [[0 4] [8 12]]
  - [[0 2] [4 6]]
answer: d
---

Without running any code, what does the following program print?

```
import numpy as np

a = np.array([[2, 4], [6, 8]])
b = np.array([[1, 1], [1, 1]])
print(a - b * 2)
```

```learn_more
For more information on boolean arrays and indexing and
operations using array syntax in two-dimensional NumPy arrays,
see Sections 7.2.4 and 13.2.2-13.2.3 in Lin et al. (2022), *An
Introduction to Python Programming for Scientists and
Engineers.*
```

---
id: intro_pfs_practice.numpy_2d_vectorized_indexing40
type: mc
title: Predicting a count produced by summing a 2-D boolean grid
teaches: numpy_2d_vectorized_indexing
requires: numpy_2d_indexing, numpy_2d_vectorized_ops
choices:
  - 1
  - 4
  - 2
  - Error
answer: c
---
Without running any code, what does the following program print?

```
import numpy as np

wind = np.array([[12, 38], [25, 45]])
print((wind > 30).sum())
```

```learn_more
For more information on boolean arrays and indexing and
operations using array syntax in two-dimensional NumPy arrays,
see Sections 7.2.4 and 13.2.2-13.2.3 in Lin et al. (2022), *An
Introduction to Python Programming for Scientists and
Engineers.*
```

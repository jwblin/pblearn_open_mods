---
id: intro_pfs_practice.numpy_2d_vectorized_indexing43
type: mc
title: Predicting a row read from a grid's boolean mask
teaches: numpy_2d_vectorized_indexing
requires: numpy_2d_indexing, numpy_2d_vectorized_ops
choices:
  - [0.1 5.8]
  - [False  True]
  - [ True False]
  - Error
answer: b
---
Without running any code, what does the following program print?

```
import numpy as np

runoff = np.array([[0.2, 4.5], [0.1, 5.8]])
mask = runoff > 1.0
print(mask[1, :])
```

```learn_more
For more information on boolean arrays and indexing and
operations using array syntax in two-dimensional NumPy arrays,
see Sections 7.2.4 and 13.2.2-13.2.3 in Lin et al. (2022), *An
Introduction to Python Programming for Scientists and
Engineers.*
```

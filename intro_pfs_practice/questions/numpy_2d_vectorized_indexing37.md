---
id: intro_pfs_practice.numpy_2d_vectorized_indexing37
type: mc
title: Predicting a grid mask built with the | operator
teaches: numpy_2d_vectorized_indexing
requires: numpy_2d_indexing, numpy_2d_vectorized_ops
choices:
  - [[False  True] [False  True]]
  - [4.5 9.2]
  - Error
  - [[ True False] [ True False]]
answer: d
---
Without running any code, what does the following program print?

```
import numpy as np

ph = np.array([[4.5, 7.0], [9.2, 6.8]])
mask = (ph < 5.0) | (ph > 9.0)
print(mask)
```

```learn_more
For more information on boolean arrays and indexing and
operations using array syntax in two-dimensional NumPy arrays,
see Sections 7.2.4 and 13.2.2-13.2.3 in Lin et al. (2022), *An
Introduction to Python Programming for Scientists and
Engineers.*
```

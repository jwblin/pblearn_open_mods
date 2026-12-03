---
id: intro_pfs_practice.numpy_2d_vectorized_indexing38
type: mc
title: Predicting a grid after capping with a boolean mask
teaches: numpy_2d_vectorized_indexing
requires: numpy_2d_indexing, numpy_2d_vectorized_ops
choices:
  - [[1800 4000] [2500 3900]]
  - [[1800 4200] [2500 3900]]
  - [[ True False] [False False]]
  - Error
answer: a
---
Without running any code, what does the following program print?

```
import numpy as np

rpm = np.array([[1800, 4200], [2500, 3900]])
rpm[rpm > 4000] = 4000
print(rpm)
```

```learn_more
For more information on boolean arrays and indexing and
operations using array syntax in two-dimensional NumPy arrays,
see Sections 7.2.4 and 13.2.2-13.2.3 in Lin et al. (2022), *An
Introduction to Python Programming for Scientists and
Engineers.*
```

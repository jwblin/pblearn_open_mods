---
id: intro_pfs_practice.numpy_1d_vectorized_indexing36
type: mc
title: Predicting an array after a floor assignment via mask
teaches: numpy_1d_vectorized_indexing
requires: numpy_1d_indexing, numpy_1d_vectorized_ops
choices:
  - [2.5 -1. 0.8 -3.2]
  - [2.5 0.  0.8 0. ]
  - [False  True False  True]
  - Error
answer: b
---
Without running any code, what does the following program print?

```
import numpy as np

depth = np.array([2.5, -1.0, 0.8, -3.2])
depth[depth < 0] = 0.0
print(depth)
```

```learn_more
For more information on boolean arrays and indexing using array
syntax, see Sections 13.2.2-13.2.3 in Lin et al. (2022), *An
Introduction to Python Programming for Scientists and
Engineers.*
```

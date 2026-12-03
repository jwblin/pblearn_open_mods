---
id: intro_pfs_practice.numpy_1d_vectorized_indexing45
type: mc
title: Predicting the full boolean array from an equality comparison
teaches: numpy_1d_vectorized_indexing
requires: numpy_1d_indexing, numpy_1d_vectorized_ops
choices:
  - [0 1 1 0 1]
  - [ True False False  True False]
  - [False  True  True False  True]
  - Error
answer: c
---
Without running any code, what does the following program print?

```
import numpy as np

status = np.array([0, 1, 1, 0, 1])
print(status == 1)
```

```learn_more
For more information on boolean arrays and indexing using array
syntax, see Sections 13.2.2-13.2.3 in Lin et al. (2022), *An
Introduction to Python Programming for Scientists and
Engineers.*
```

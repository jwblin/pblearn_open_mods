---
id: intro_pfs_practice.numpy_1d_vectorized_indexing31
type: mc
title: Predicting a boolean mask of alarm states
teaches: numpy_1d_vectorized_indexing
requires: numpy_1d_indexing, numpy_1d_vectorized_ops
choices:
  - [False  True False  True False]
  - [10 55  8 60 20]
  - [ True False  True False  True]
  - Error
answer: a
---
Without running any code, what does the following program print?

```
import numpy as np

alarm = np.array([10, 55, 8, 60, 20])
print(alarm > 50)
```

```learn_more
For more information on boolean arrays and indexing using array
syntax, see Sections 13.2.2-13.2.3 in Lin et al. (2022), *An
Introduction to Python Programming for Scientists and
Engineers.*
```

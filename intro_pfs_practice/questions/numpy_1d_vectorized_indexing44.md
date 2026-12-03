---
id: intro_pfs_practice.numpy_1d_vectorized_indexing44
type: mc
title: Predicting the result of two chained boolean masks
teaches: numpy_1d_vectorized_indexing
requires: numpy_1d_indexing, numpy_1d_vectorized_ops
choices:
  - [2.1 1.2]
  - [5.6 3.3]
  - [3.3 5.6]
  - Error
answer: b
---
Without running any code, what does the following program print?

```
import numpy as np

mass = np.array([2.1, 5.6, 3.3, 7.8, 1.2])
heavy = mass[mass > 3.0]
print(heavy[heavy < 6.0])
```

```learn_more
For more information on boolean arrays and indexing using array
syntax, see Sections 13.2.2-13.2.3 in Lin et al. (2022), *An
Introduction to Python Programming for Scientists and
Engineers.*
```

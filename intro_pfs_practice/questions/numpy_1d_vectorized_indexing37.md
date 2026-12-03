---
id: intro_pfs_practice.numpy_1d_vectorized_indexing37
type: mc
title: Predicting a count produced by summing a boolean array
teaches: numpy_1d_vectorized_indexing
requires: numpy_1d_indexing, numpy_1d_vectorized_ops
choices:
  - 5
  - 0
  - 2
  - Error
answer: c
---
Without running any code, what does the following program print?

```
import numpy as np

wind = np.array([12, 38, 25, 45, 18])
print((wind > 30).sum())
```

```learn_more
For more information on boolean arrays and indexing using array
syntax, see Sections 13.2.2-13.2.3 in Lin et al. (2022), *An
Introduction to Python Programming for Scientists and
Engineers.*
```

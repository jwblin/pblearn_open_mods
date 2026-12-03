---
id: intro_pfs_practice.numpy_1d_vectorized_indexing42
type: mc
title: Predicting the output of a basic boolean mask on magma flow
teaches: numpy_1d_vectorized_indexing
requires: numpy_1d_indexing, numpy_1d_vectorized_ops
choices:
  - [5 2 9]
  - [ True  True]
  - Error
  - [18 23]
answer: d
---
Without running any code, what does the following program print?

```
import numpy as np

flux = np.array([5, 18, 2, 23, 9])
print(flux[flux > 10])
```

```learn_more
For more information on boolean arrays and indexing using array
syntax, see Sections 13.2.2-13.2.3 in Lin et al. (2022), *An
Introduction to Python Programming for Scientists and
Engineers.*
```

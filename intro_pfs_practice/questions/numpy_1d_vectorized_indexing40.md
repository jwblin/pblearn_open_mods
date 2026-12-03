---
id: intro_pfs_practice.numpy_1d_vectorized_indexing40
type: mc
title: Predicting a slice taken from a boolean mask
teaches: numpy_1d_vectorized_indexing
requires: numpy_1d_indexing, numpy_1d_vectorized_ops
choices:
  - [4.5 0.1 5.8]
  - [ True False  True]
  - [False  True False]
  - Error
answer: b
---
Without running any code, what does the following program print?

```
import numpy as np

runoff = np.array([0.2, 4.5, 0.1, 5.8, 0.3, 6.1])
mask = runoff > 1.0
print(mask[1:4])
```

```learn_more
For more information on boolean arrays and indexing using array
syntax, see Sections 13.2.2-13.2.3 in Lin et al. (2022), *An
Introduction to Python Programming for Scientists and
Engineers.*
```

---
id: intro_pfs_practice.numpy_1d_vectorized_indexing34
type: mc
title: Predicting a mask built with the | operator
teaches: numpy_1d_vectorized_indexing
requires: numpy_1d_indexing, numpy_1d_vectorized_ops
choices:
  - [False  True False  True]
  - [4.5 9.2]
  - Error
  - [ True False  True False]
answer: d
---
Without running any code, what does the following program print?

```
import numpy as np

ph = np.array([4.5, 7.0, 9.2, 6.8])
mask = (ph < 5.0) | (ph > 9.0)
print(mask)
```

```learn_more
For more information on boolean arrays and indexing using array
syntax, see Sections 13.2.2-13.2.3 in Lin et al. (2022), *An
Introduction to Python Programming for Scientists and
Engineers.*
```

---
id: intro_pfs_practice.numpy_2d_vectorized_indexing42
type: mc
title: Predicting a single cell read from a 2-D boolean mask
teaches: numpy_2d_vectorized_indexing
requires: numpy_2d_indexing, numpy_2d_vectorized_ops
choices:
  - False
  - True
  - 92
  - Error
answer: a
---
Without running any code, what does the following program print?

```
import numpy as np

yield_pct = np.array([[88, 92], [76, 95]])
mask = yield_pct < 90
print(mask[0, 1])
```

```learn_more
For more information on boolean arrays and indexing and
operations using array syntax in two-dimensional NumPy arrays,
see Sections 7.2.4 and 13.2.2-13.2.3 in Lin et al. (2022), *An
Introduction to Python Programming for Scientists and
Engineers.*
```

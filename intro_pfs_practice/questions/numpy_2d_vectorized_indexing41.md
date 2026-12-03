---
id: intro_pfs_practice.numpy_2d_vectorized_indexing41
type: mc
title: Predicting a count of grid cells within a safe range
teaches: numpy_2d_vectorized_indexing
requires: numpy_2d_indexing, numpy_2d_vectorized_ops
choices:
  - 2
  - 4
  - Error
  - 3
answer: d
---
Without running any code, what does the following program print?

```
import numpy as np

charge = np.array([[20, 55], [80, 45]])
print(((charge >= 40) & (charge <= 90)).sum())
```

```learn_more
For more information on boolean arrays and indexing and
operations using array syntax in two-dimensional NumPy arrays,
see Sections 7.2.4 and 13.2.2-13.2.3 in Lin et al. (2022), *An
Introduction to Python Programming for Scientists and
Engineers.*
```

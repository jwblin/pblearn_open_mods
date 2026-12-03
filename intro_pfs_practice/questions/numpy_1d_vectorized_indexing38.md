---
id: intro_pfs_practice.numpy_1d_vectorized_indexing38
type: mc
title: Predicting a count of cells within a safe range
teaches: numpy_1d_vectorized_indexing
requires: numpy_1d_indexing, numpy_1d_vectorized_ops
choices:
  - 2
  - 5
  - Error
  - 3
answer: d
---
Without running any code, what does the following program print?

```
import numpy as np

charge = np.array([20, 55, 80, 45, 95])
print(((charge >= 40) & (charge <= 90)).sum())
```

```learn_more
For more information on boolean arrays and indexing using array
syntax, see Sections 13.2.2-13.2.3 in Lin et al. (2022), *An
Introduction to Python Programming for Scientists and
Engineers.*
```

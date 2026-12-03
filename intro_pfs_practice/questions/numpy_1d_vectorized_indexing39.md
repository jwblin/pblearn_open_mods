---
id: intro_pfs_practice.numpy_1d_vectorized_indexing39
type: mc
title: Predicting a single element read from a boolean mask
teaches: numpy_1d_vectorized_indexing
requires: numpy_1d_indexing, numpy_1d_vectorized_ops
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

yield_pct = np.array([88, 92, 76, 95])
mask = yield_pct < 90
print(mask[1])
```

```learn_more
For more information on boolean arrays and indexing using array
syntax, see Sections 13.2.2-13.2.3 in Lin et al. (2022), *An
Introduction to Python Programming for Scientists and
Engineers.*
```

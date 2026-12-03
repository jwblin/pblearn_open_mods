---
id: intro_pfs_practice.numpy_1d_vectorized_indexing32
type: mc
title: Predicting filtered output from a dam spillway log
teaches: numpy_1d_vectorized_indexing
requires: numpy_1d_indexing, numpy_1d_vectorized_ops
choices:
  - [120 80 150]
  - [340 410]
  - [ True False  True]
  - Error
answer: b
---
Without running any code, what does the following program print?

```
import numpy as np

flow = np.array([120, 340, 80, 410, 150])
print(flow[flow >= 300])
```

```learn_more
For more information on boolean arrays and indexing using array
syntax, see Sections 13.2.2-13.2.3 in Lin et al. (2022), *An
Introduction to Python Programming for Scientists and
Engineers.*
```

---
id: intro_pfs_practice.numpy_1d_vectorized_indexing35
type: mc
title: Predicting an array after capping with a boolean mask
teaches: numpy_1d_vectorized_indexing
requires: numpy_1d_indexing, numpy_1d_vectorized_ops
choices:
  - [1800 4000 2500 3900]
  - [1800 4200 2500 3900]
  - [ True False  True False]
  - Error
answer: a
---
Without running any code, what does the following program print?

```
import numpy as np

rpm = np.array([1800, 4200, 2500, 3900])
rpm[rpm > 4000] = 4000
print(rpm)
```

```learn_more
For more information on boolean arrays and indexing using array
syntax, see Sections 13.2.2-13.2.3 in Lin et al. (2022), *An
Introduction to Python Programming for Scientists and
Engineers.*
```

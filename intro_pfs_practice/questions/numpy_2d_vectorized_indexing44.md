---
id: intro_pfs_practice.numpy_2d_vectorized_indexing44
type: mc
title: Predicting what happens combining 2-D conditions with 'and'
teaches: numpy_2d_vectorized_indexing
requires: numpy_2d_indexing, numpy_2d_vectorized_ops
choices:
  - [[False  True] [ True False]]
  - True
  - Error
  - False
answer: c
---
Without running any code, what does the following program print?

```
import numpy as np

dose = np.array([[5, 12], [8, 20]])
cond1 = dose > 6
cond2 = dose < 15
print(cond1 and cond2)
```

```learn_more
For more information on boolean arrays and indexing and
operations using array syntax in two-dimensional NumPy arrays,
see Sections 7.2.4 and 13.2.2-13.2.3 in Lin et al. (2022), *An
Introduction to Python Programming for Scientists and
Engineers.*
```

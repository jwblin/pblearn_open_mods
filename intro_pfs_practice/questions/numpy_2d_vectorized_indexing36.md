---
id: intro_pfs_practice.numpy_2d_vectorized_indexing36
type: mc
title: Predicting the result of combining 2-D conditions with 'or'
teaches: numpy_2d_vectorized_indexing
requires: numpy_2d_indexing, numpy_2d_vectorized_ops
choices:
  - [[ True False] [False  True]]
  - True
  - Error
  - False
answer: c
---
Without running any code, what does the following program print?

```
import numpy as np

pressure = np.array([[30, 70], [50, 90]])
cond1 = pressure < 40
cond2 = pressure > 80
print(cond1 or cond2)
```

```learn_more
For more information on boolean arrays and indexing and
operations using array syntax in two-dimensional NumPy arrays,
see Sections 7.2.4 and 13.2.2-13.2.3 in Lin et al. (2022), *An
Introduction to Python Programming for Scientists and
Engineers.*
```

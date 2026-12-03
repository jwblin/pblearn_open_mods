---
id: intro_pfs_practice.numpy_1d_vectorized_indexing41
type: mc
title: Predicting what happens combining array conditions with 'and'
teaches: numpy_1d_vectorized_indexing
requires: numpy_1d_indexing, numpy_1d_vectorized_ops
choices:
  - [False  True  True False]
  - True
  - Error
  - False
answer: c
---
Without running any code, what does the following program print?

```
import numpy as np

dose = np.array([5, 12, 8, 20])
cond1 = dose > 6
cond2 = dose < 15
print(cond1 and cond2)
```

```learn_more
For more information on boolean arrays and indexing using array
syntax, see Sections 13.2.2-13.2.3 in Lin et al. (2022), *An
Introduction to Python Programming for Scientists and
Engineers.*
```

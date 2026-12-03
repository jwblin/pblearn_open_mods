---
id: intro_pfs_practice.numpy_2d_indexing45
type: mc
title: Predicting a row slice from a core-sample grid
teaches: numpy_2d_indexing
requires: numpy_2d_arrays
choices:
  - [ 8 12 16]
  - [ 9 13 17]
  - [8 9]
  - Error
answer: b
---
Without running any code, what does the following program print?

```
import numpy as np

core = np.array([[8, 12, 16], [9, 13, 17]])
print(core[1])
```

```learn_more
For more information on two-dimensional NumPy array indexing,
see Sections 7.2.1-7.2.3 and 7.2.5 in Lin et al. (2022), *An
Introduction to Python Programming for Scientists and
Engineers.*
```

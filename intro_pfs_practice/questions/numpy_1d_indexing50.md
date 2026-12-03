---
id: intro_pfs_practice.numpy_1d_indexing50
type: mc
title: Predicting the output of a slice to the end using a negative start
teaches: numpy_1d_indexing
requires: numpy_1d_arrays
choices:
  - [27 36 45]
  - [9 18]
  - [18 27 36]
  - [27 36]
answer: a
---

Without running any code, what does the following program print?

```
import numpy as np

data = np.array([9, 18, 27, 36, 45])
print(data[-3:])
```

```learn_more
For more information on accessing elements in NumPy arrays, see
Sections 5.2.6, 6.2.1, and 6.2.3 in Lin et al. (2022), *An
Introduction to Python Programming for Scientists and
Engineers.*
```

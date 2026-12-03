---
id: intro_pfs_practice.numpy_1d_indexing49
type: mc
title: Predicting the output of a slice from the start
teaches: numpy_1d_indexing
requires: numpy_1d_arrays
choices:
  - [21 28 35]
  - [14 21]
  - [7 14 21]
  - [ 7 14]
answer: d
---

Without running any code, what does the following program print?

```
import numpy as np

data = np.array([7, 14, 21, 28, 35])
print(data[:2])
```

```learn_more
For more information on accessing elements in NumPy arrays, see
Sections 5.2.6, 6.2.1, and 6.2.3 in Lin et al. (2022), *An
Introduction to Python Programming for Scientists and
Engineers.*
```

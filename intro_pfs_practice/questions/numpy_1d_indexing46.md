---
id: intro_pfs_practice.numpy_1d_indexing46
type: mc
title: Predicting the output of a numpy slice
teaches: numpy_1d_indexing
requires: numpy_1d_arrays
choices:
  - [10 15 20]
  - [10 15]
  - [5 10 15 20]
  - [15 20 25]
answer: a
---

Without running any code, what does the following program print?

```
import numpy as np

data = np.array([5, 10, 15, 20, 25])
print(data[1:4])
```

```learn_more
For more information on accessing elements in NumPy arrays, see
Sections 5.2.6, 6.2.1, and 6.2.3 in Lin et al. (2022), *An
Introduction to Python Programming for Scientists and
Engineers.*
```

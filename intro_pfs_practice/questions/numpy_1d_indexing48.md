---
id: intro_pfs_practice.numpy_1d_indexing48
type: mc
title: Predicting the output of a slice into sound-level readings
teaches: numpy_1d_indexing
requires: numpy_1d_arrays
choices:
  - [55 62]
  - [62 50 58]
  - [62 50]
  - [48 55]
answer: c
---

Without running any code, what does the following program print?

```
import numpy as np

levels = np.array([48, 55, 62, 50, 58])
print(levels[2:4])
```

```learn_more
For more information on accessing elements in NumPy arrays, see
Sections 5.2.6, 6.2.1, and 6.2.3 in Lin et al. (2022), *An
Introduction to Python Programming for Scientists and
Engineers.*
```

---
id: intro_pfs_practice.numpy_2d_indexing44
type: mc
title: Predicting a single-element access into a dosage grid
teaches: numpy_2d_indexing
requires: numpy_2d_arrays
choices:
  - 75
  - 50
  - 100
  - 125
answer: a
---
Without running any code, what does the following program print?

```
import numpy as np

dosage = np.array([[50, 75], [100, 125]])
print(dosage[0, 1])
```

```learn_more
For more information on two-dimensional NumPy array indexing,
see Sections 7.2.1-7.2.3 and 7.2.5 in Lin et al. (2022), *An
Introduction to Python Programming for Scientists and
Engineers.*
```

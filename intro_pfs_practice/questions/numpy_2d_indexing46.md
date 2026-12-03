---
id: intro_pfs_practice.numpy_2d_indexing46
type: mc
title: Predicting a column slice from a turbine-output grid
teaches: numpy_2d_indexing
requires: numpy_2d_arrays
choices:
  - [40 38]
  - [55 50]
  - [62 60]
  - Error
answer: c
---
Without running any code, what does the following program print?

```
import numpy as np

turbine = np.array([[40, 55, 62], [38, 50, 60]])
print(turbine[:, 2])
```

```learn_more
For more information on two-dimensional NumPy array indexing,
see Sections 7.2.1-7.2.3 and 7.2.5 in Lin et al. (2022), *An
Introduction to Python Programming for Scientists and
Engineers.*
```

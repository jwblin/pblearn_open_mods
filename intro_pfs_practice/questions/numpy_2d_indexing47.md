---
id: intro_pfs_practice.numpy_2d_indexing47
type: mc
title: Predicting a sub-grid slice from a wafer-defect map
teaches: numpy_2d_indexing
requires: numpy_2d_arrays
choices:
  - [[1 2] [5 6]]
  - [[11 12] [15 16]]
  - Error
  - [[ 6  7] [10 11]]
answer: d
---
Without running any code, what does the following program print?

```
import numpy as np

wafer = np.array(
    [[1, 2, 3, 4], [5, 6, 7, 8], [9, 10, 11, 12], [13, 14, 15, 16]]
)
print(wafer[1:3, 1:3])
```

```learn_more
For more information on two-dimensional NumPy array indexing,
see Sections 7.2.1-7.2.3 and 7.2.5 in Lin et al. (2022), *An
Introduction to Python Programming for Scientists and
Engineers.*
```

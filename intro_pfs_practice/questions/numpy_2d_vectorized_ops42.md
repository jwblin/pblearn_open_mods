---
id: intro_pfs_practice.numpy_2d_vectorized_ops42
type: mc
title: Predicting what happens when adding mismatched grid shapes
teaches: numpy_2d_vectorized_ops
requires: numpy_2d_arrays, numpy_1d_vectorized_ops
choices:
  - Error -- the two shapes are not compatible
  - It broadcasts by repeating the smaller array's rows
  - It pads the smaller array with zeros to match
  - It adds only the columns that overlap, ignoring the rest
answer: a
---

Without running any code, what happens when the following program runs?

```
import numpy as np

a = np.array([[1, 2, 3], [4, 5, 6]])
b = np.array([[1, 2], [3, 4]])
print(a + b)
```

```learn_more
For more information on boolean arrays and indexing and
operations using array syntax in two-dimensional NumPy arrays,
see Sections 7.2.4 and 13.2.2-13.2.3 in Lin et al. (2022), *An
Introduction to Python Programming for Scientists and
Engineers.*
```

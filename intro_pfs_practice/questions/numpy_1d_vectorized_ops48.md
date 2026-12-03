---
id: intro_pfs_practice.numpy_1d_vectorized_ops48
type: mc
title: Predicting what happens when two 1-D arrays have different lengths
teaches: numpy_1d_vectorized_ops
requires: numpy_1d_arrays, arithmetic
choices:
  - Error -- the two arrays have different shapes
  - [2 4 3]
  - [1 2 3 1 2]
  - It broadcasts `b` by repeating its last element
answer: a
---

Without running any code, what happens when the following program runs?

```
import numpy as np

a = np.array([1, 2, 3])
b = np.array([1, 2])
print(a + b)
```

```learn_more
For more information on basic NumPy arrays, see Sections 5.2.6,
6.2.1-6.2.3, and 9.2.2 in Lin et al. (2022), *An Introduction to
Python Programming for Scientists and Engineers.*
```

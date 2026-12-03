---
id: intro_pfs_practice.numpy_1d_vectorized_ops43
type: mc
title: Predicting the output of a scaled array added to another
teaches: numpy_1d_vectorized_ops
requires: numpy_1d_arrays, arithmetic
choices:
  - [12 23 34]
  - [4 6 8]
  - [14 26 38]
  - [14 26 38]
answer: d
---

Without running any code, what does the following program print?

```
import numpy as np

a = np.array([2, 3, 4])
b = np.array([10, 20, 30])
print(a * 2 + b)
```

```learn_more
For more information on basic NumPy arrays, see Sections 5.2.6,
6.2.1-6.2.3, and 9.2.2 in Lin et al. (2022), *An Introduction to
Python Programming for Scientists and Engineers.*
```

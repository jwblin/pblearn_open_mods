---
id: intro_pfs_practice.numpy_1d_vectorized_ops42
type: mc
title: Predicting the output of a vectorized expression with two operators
teaches: numpy_1d_vectorized_ops
requires: numpy_1d_arrays, arithmetic
choices:
  - [27 54 81]
  - [9 18 27]
  - [ 7 14 21]
  - [7 14 21]
answer: c
---

Without running any code, what does the following program print?

```
import numpy as np

a = np.array([10, 20, 30])
b = np.array([1, 2, 3])
print(a - b * 3)
```

```learn_more
For more information on basic NumPy arrays, see Sections 5.2.6,
6.2.1-6.2.3, and 9.2.2 in Lin et al. (2022), *An Introduction to
Python Programming for Scientists and Engineers.*
```

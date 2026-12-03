---
id: intro_pfs_practice.numpy_1d_vectorized_ops41
type: mc
title: Predicting the output of dividing two arrays
teaches: numpy_1d_vectorized_ops
requires: numpy_1d_arrays, arithmetic
choices:
  - [3 3 4]
  - [3. 3. 4.]
  - Error
  - [27 147 256]
answer: b
---

Without running any code, what does the following program print?

```
import numpy as np

a = np.array([9, 21, 32])
b = np.array([3, 7, 8])
print(a / b)
```

```learn_more
For more information on basic NumPy arrays, see Sections 5.2.6,
6.2.1-6.2.3, and 9.2.2 in Lin et al. (2022), *An Introduction to
Python Programming for Scientists and Engineers.*
```

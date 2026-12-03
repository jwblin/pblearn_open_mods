---
id: intro_pfs_practice.numpy_1d_vectorized_ops39
type: mc
title: Predicting the output of dividing an array by a scalar
teaches: numpy_1d_vectorized_ops
requires: numpy_1d_arrays, arithmetic
choices:
  - [2 3 5]
  - [6 12 24]
  - Error
  - [2. 3. 5.]
answer: d
---

Without running any code, what does the following program print?

```
import numpy as np

data = np.array([12, 18, 30])
print(data / 6)
```

```learn_more
For more information on basic NumPy arrays, see Sections 5.2.6,
6.2.1-6.2.3, and 9.2.2 in Lin et al. (2022), *An Introduction to
Python Programming for Scientists and Engineers.*
```

---
id: intro_pfs_practice.numpy_1d_vectorized_ops49
type: mc
title: Predicting the output of averaging two arrays
teaches: numpy_1d_vectorized_ops
requires: numpy_1d_arrays, arithmetic
choices:
  - [8. 12.5 6.]
  - [ 8.  12.5  6. ]
  - [16. 25. 12.]
  - Error
answer: b
---

Without running any code, what does the following program print?

```
import numpy as np

a = np.array([12.0, 20.0, 9.0])
b = np.array([4.0, 5.0, 3.0])
print((a + b) / 2)
```

```learn_more
For more information on basic NumPy arrays, see Sections 5.2.6,
6.2.1-6.2.3, and 9.2.2 in Lin et al. (2022), *An Introduction to
Python Programming for Scientists and Engineers.*
```

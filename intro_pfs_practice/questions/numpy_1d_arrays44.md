---
id: intro_pfs_practice.numpy_1d_arrays44
type: mc
title: Predicting the shape of a joint-torque array
teaches: numpy_1d_arrays
requires: lists, modules_imports, functions_basic
choices:
  - (1, 4)
  - 4
  - (4,)
  - (4, 4)
answer: c
---

Without running any code, what does the following program print?

```
import numpy as np

torque = np.array([5.0, 10.0, 15.0, 20.0])
print(torque.shape)
```

```learn_more
For more information on basic NumPy arrays, see Sections 5.2.6,
6.2.1-6.2.3, and 9.2.2 in Lin et al. (2022), *An Introduction to
Python Programming for Scientists and Engineers.*
```

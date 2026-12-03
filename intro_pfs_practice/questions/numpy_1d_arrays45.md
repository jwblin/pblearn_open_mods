---
id: intro_pfs_practice.numpy_1d_arrays45
type: mc
title: Predicting the shape of a fixed-step array
teaches: numpy_1d_arrays
requires: lists, modules_imports, functions_basic
choices:
  - (3,)
  - (12,)
  - (0, 12)
  - (4,)
answer: d
---

Without running any code, what does the following program print?

```
import numpy as np

samples = np.arange(0, 12, 3)
print(samples.shape)
```

```learn_more
For more information on basic NumPy arrays, see Sections 5.2.6,
6.2.1-6.2.3, and 9.2.2 in Lin et al. (2022), *An Introduction to
Python Programming for Scientists and Engineers.*
```

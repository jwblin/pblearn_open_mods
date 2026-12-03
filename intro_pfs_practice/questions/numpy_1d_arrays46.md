---
id: intro_pfs_practice.numpy_1d_arrays46
type: mc
title: Predicting the shape of a linspace dosage array
teaches: numpy_1d_arrays
requires: lists, modules_imports, functions_basic, keyword_arguments
choices:
  - (6,)
  - (1,)
  - (0, 1)
  - 6
answer: a
---

Without running any code, what does the following program print?

```
import numpy as np

doses = np.linspace(0, 1, num=6)
print(doses.shape)
```

```learn_more
For more information on basic NumPy arrays, see Sections 5.2.6,
6.2.1-6.2.3, and 9.2.2 in Lin et al. (2022), *An Introduction to
Python Programming for Scientists and Engineers.*
```

---
id: intro_pfs_practice.numpy_1d_arrays47
type: mc
title: Recognizing the shape of a single-element reading array
teaches: numpy_1d_arrays
requires: lists, modules_imports, functions_basic
choices:
  - ()
  - (1,)
  - (99,)
  - 99
answer: b
---

Without running any code, what does the following program print?

```
import numpy as np

reading = np.array([99])
print(reading.shape)
```

```learn_more
For more information on basic NumPy arrays, see Sections 5.2.6,
6.2.1-6.2.3, and 9.2.2 in Lin et al. (2022), *An Introduction to
Python Programming for Scientists and Engineers.*
```

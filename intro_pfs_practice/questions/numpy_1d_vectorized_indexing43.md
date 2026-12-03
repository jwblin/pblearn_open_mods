---
id: intro_pfs_practice.numpy_1d_vectorized_indexing43
type: mc
title: Predicting the output of a strict less-than mask
teaches: numpy_1d_vectorized_indexing
requires: numpy_1d_indexing, numpy_1d_vectorized_ops
choices:
  - [450 390]
  - [620 700 510]
  - [ True False  True False False]
  - Error
answer: a
---
Without running any code, what does the following program print?

```
import numpy as np

wavelength = np.array([450, 620, 390, 700, 510])
print(wavelength[wavelength < 500])
```

```learn_more
For more information on boolean arrays and indexing using array
syntax, see Sections 13.2.2-13.2.3 in Lin et al. (2022), *An
Introduction to Python Programming for Scientists and
Engineers.*
```

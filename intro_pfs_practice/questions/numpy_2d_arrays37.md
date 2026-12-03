---
id: intro_pfs_practice.numpy_2d_arrays37
type: short
title: Determining how many columns a rainfall grid covers
teaches: numpy_2d_arrays
requires: numpy_1d_arrays
answer:
  - 3
---

A weather station records rainfall (in mm) at `2` sites across several time
slots in a day, arranged one row per site and one column per time slot. Without
running any code, what does the following program print?

```
import numpy as np

readings = np.array([[0.0, 5.2, 12.4], [3.1, 0.0, 8.7]])
print(readings.shape[1])
```

```learn_more
For more information on creating basic two-dimensional NumPy
arrays, see Sections 7.2.1-7.2.2 in Lin et al. (2022), *An
Introduction to Python Programming for Scientists and
Engineers.*
```

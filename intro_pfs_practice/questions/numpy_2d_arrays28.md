---
id: intro_pfs_practice.numpy_2d_arrays28
type: code
title: Counting every value in a horticulture growth-rate grid
teaches: numpy_2d_arrays
requires: numpy_1d_arrays
---
A horticulturist records growth rate (in cm/week) from `4` plant varieties
across `2` greenhouse zones, arranged one row per variety and one column per
zone: `[[1.2, 1.4], [0.9, 1.0], [1.5, 1.6], [1.1, 1.3]]`. Import `numpy` under
its conventional alias `np`. Assign `growth` the array built from that nested
list, then print how many individual growth readings the whole grid contains.

```starter
# your code here
```

```expected
8
```

```solution
import numpy as np

growth = np.array([[1.2, 1.4], [0.9, 1.0], [1.5, 1.6], [1.1, 1.3]])
print(growth.size)
```

```learn_more
For more information on creating basic two-dimensional NumPy
arrays, see Sections 7.2.1-7.2.2 in Lin et al. (2022), *An
Introduction to Python Programming for Scientists and
Engineers.*
```

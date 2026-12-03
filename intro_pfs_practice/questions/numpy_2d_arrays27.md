---
id: intro_pfs_practice.numpy_2d_arrays27
type: code
title: Counting every value in an epidemiology case grid
teaches: numpy_2d_arrays
requires: numpy_1d_arrays
---
An epidemiologist records new case counts from `3` districts across `4` weeks,
arranged one row per district and one column per week: `[[12, 15, 10, 8], [20,
22, 18, 16], [5, 6, 4, 3]]`. Import `numpy` under its conventional alias `np`.
Assign `cases` the array built from that nested list, then print how many
individual case counts the whole grid contains.

```starter
# your code here
```

```expected
12
```

```solution
import numpy as np

cases = np.array([[12, 15, 10, 8], [20, 22, 18, 16], [5, 6, 4, 3]])
print(cases.size)
```

```learn_more
For more information on creating basic two-dimensional NumPy
arrays, see Sections 7.2.1-7.2.2 in Lin et al. (2022), *An
Introduction to Python Programming for Scientists and
Engineers.*
```

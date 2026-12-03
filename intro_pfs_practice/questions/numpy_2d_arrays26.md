---
id: intro_pfs_practice.numpy_2d_arrays26
type: code
title: Counting every value in a crop-yield grid
teaches: numpy_2d_arrays
requires: numpy_1d_arrays
---
An agronomist records crop yields (in tons/hectare) from `2` fields across `3`
plots each, arranged one row per field and one column per plot: `[[4.2, 3.8,
4.5], [5.0, 4.1, 3.9]]`. Import `numpy` under its conventional alias `np`.
Assign `yields` the array built from that nested list, then print how many
individual yield values the whole grid contains.

```starter
# your code here
```

```expected
6
```

```solution
import numpy as np

yields = np.array([[4.2, 3.8, 4.5], [5.0, 4.1, 3.9]])
print(yields.size)
```

```learn_more
For more information on creating basic two-dimensional NumPy
arrays, see Sections 7.2.1-7.2.2 in Lin et al. (2022), *An
Introduction to Python Programming for Scientists and
Engineers.*
```

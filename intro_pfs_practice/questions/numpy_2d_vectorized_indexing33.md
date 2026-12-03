---
id: intro_pfs_practice.numpy_2d_vectorized_indexing33
type: code
title: Reading one column of a boolean mask of short-wavelength flags
teaches: numpy_2d_vectorized_indexing
requires: numpy_2d_indexing, numpy_2d_vectorized_ops
---
A spectroscopist logs peak wavelength (in nm) at `6` points arranged in
a `3`-row, `2`-column grid: `[[450, 620], [390, 700], [510, 480]]`.
Import `numpy` under its conventional alias `np`. Assign `wavelength`
the array built from that nested list. Assign `mask` the result of
`wavelength < 500`. A boolean array indexes just like any other array:
using numpy's comma notation, print the first column of `mask`, in full.

```starter
# your code here
```

```expected
[ True  True False]
```

```solution
import numpy as np

wavelength = np.array([[450, 620], [390, 700], [510, 480]])
mask = wavelength < 500
print(mask[:, 0])
```

```learn_more
For more information on boolean arrays and indexing and
operations using array syntax in two-dimensional NumPy arrays,
see Sections 7.2.4 and 13.2.2-13.2.3 in Lin et al. (2022), *An
Introduction to Python Programming for Scientists and
Engineers.*
```

---
id: intro_pfs_practice.numpy_2d_vectorized_indexing24
type: code
title: Zeroing out invalid negative porosity readings in a grid
teaches: numpy_2d_vectorized_indexing
requires: numpy_2d_indexing, numpy_2d_vectorized_ops
---
A geologist's automated core logger records rock porosity (as a
percentage) across `9` samples arranged in a `3`-row, `3`-column grid,
where a calibration glitch occasionally records a negative value: `[[18,
-4, 22], [-2, 15, 20], [-1, 25, 12]]`. Import `numpy` under its
conventional alias `np`. Assign `porosity` the array built from that
nested list. Replace every entry below `0` up to `0`, in place, with no
explicit loop, then print `porosity`.

```starter
# your code here
```

```expected
[[18  0 22]
 [ 0 15 20]
 [ 0 25 12]]
```

```solution
import numpy as np

porosity = np.array([[18, -4, 22], [-2, 15, 20], [-1, 25, 12]])
porosity[porosity < 0] = 0
print(porosity)
```

```learn_more
For more information on boolean arrays and indexing and
operations using array syntax in two-dimensional NumPy arrays,
see Sections 7.2.4 and 13.2.2-13.2.3 in Lin et al. (2022), *An
Introduction to Python Programming for Scientists and
Engineers.*
```

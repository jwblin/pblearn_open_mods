---
id: intro_pfs_practice.numpy_1d_vectorized_indexing29
type: code
title: Slicing a boolean array of flagged wells
teaches: numpy_1d_vectorized_indexing
requires: numpy_1d_indexing, numpy_1d_vectorized_ops
---
A hydrologist logs six daily totals of well drawdown (in meters), many
of them within limits. Import `numpy` under its conventional alias `np`.
Assign `drawdown` the array `np.array([0.1, 1.8, 0.2, 2.5, 0.3, 3.1])`.
Assign `mask` the result of `drawdown > 1.0`. A boolean array slices
just like any other array: print `mask[2:5]`.

```starter
# your code here
```

```expected
[False  True False]
```

```solution
import numpy as np

drawdown = np.array([0.1, 1.8, 0.2, 2.5, 0.3, 3.1])
mask = drawdown > 1.0
print(mask[2:5])
```

```learn_more
For more information on boolean arrays and indexing using array
syntax, see Sections 13.2.2-13.2.3 in Lin et al. (2022), *An
Introduction to Python Programming for Scientists and
Engineers.*
```

---
id: intro_pfs_practice.numpy_1d_vectorized_indexing28
type: code
title: Printing the boolean array a comparison produces for torque
teaches: numpy_1d_vectorized_indexing
requires: numpy_1d_indexing, numpy_1d_vectorized_ops
---
A mechanical engineer logs six torque readings (in N*m) from a wrench
calibration run. Import `numpy` under its conventional alias `np`.
Assign `torque` the array `np.array([12, 28, 35, 19, 40, 22])`. Assign
`mask` the result of `torque > 25` -- don't use it to filter anything
yet. Print `mask` itself, so you can see exactly what a comparison on a
whole array produces.

```starter
# your code here
```

```expected
[False  True  True False  True False]
```

```solution
import numpy as np

torque = np.array([12, 28, 35, 19, 40, 22])
mask = torque > 25
print(mask)
```

```learn_more
For more information on boolean arrays and indexing using array
syntax, see Sections 13.2.2-13.2.3 in Lin et al. (2022), *An
Introduction to Python Programming for Scientists and
Engineers.*
```
